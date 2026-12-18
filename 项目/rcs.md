# RCS 移动机器人调度控制系统架构与核心功能详解

## 1. 整体架构与微服务划分

### 1.1 系统整体架构

RCS（Robot Control System）基于 `go-zero` 构建，实际运行包含 6 个核心服务：统一网关 `rcs-gateway`、4 个注册到 `Nacos` 的业务与协议 gRPC 服务（`rcs-agv`、`rcs-map`、`rcs-orchestrator`、`rcs-vda`），以及事件驱动调度内核 `rcs-dispatch`。

```mermaid
flowchart TD
    Client["前端门户 / FMS / 第三方系统"]
    GW["rcs-gateway (8110)"]
    Nacos["Nacos 服务发现 (8849)"]

    subgraph Services["核心微服务"]
        Orch["rcs-orchestrator (9096)"]
        Map["rcs-map (9095)"]
        Agv["rcs-agv (9094)"]
        Vda["rcs-vda (9097)"]
    end

    Dispatch["rcs-dispatch 事件驱动内核 (19110)"]

    subgraph Infra["数据与中间件"]
        PG["PostgreSQL (业务库 / 乐观锁 / Outbox)"]
        Redis["Redis (Stream / Lua锁 / 快照)"]
        Broker["MQTT Broker (1883)"]
    end

    Robots["多品牌叉车 / agvsim 仿真车队"]

    Client --> GW
    GW -.-> Nacos
    GW --> Orch
    GW --> Map
    GW --> Agv
    GW --> Vda
    GW -->|"boardproxy 只读代理"| Dispatch

    Orch --> Map
    Agv --> Map

    Orch --> PG
    Orch -->|"任务事件"| Redis
    Map --> PG
    Map <-->|"编辑锁"| Redis
    Agv --> PG

    Dispatch --> PG
    Dispatch <-->|"消费 / Lua锁 / 快照"| Redis
    Dispatch <-->|"gRPC 指令与增量流"| Vda
    Dispatch -->|"回调与对账"| Client

    Vda <--> Broker <--> Robots
```

**以「成品托盘入库」为例走一遍全链路：**
假设产线接驳口 `IN-01` 放着一只成品托盘（载具编号 `CAR-88`），FMS 下发入库指令，要求把 `CAR-88` 搬到高位货架 2 层库位 `A-01-L2`：
1. **网关入口**：FMS 带着 Bearer Token 调用 `rcs-gateway`（8110）建组接口。网关验签后通过 `Nacos` 找到 `rcs-orchestrator`（9096）发起 gRPC 调用。
2. **工作流建组**：`rcs-orchestrator` 读取「成品入库」场景模板，调用 `rcs-map`（9095）确认点位 `IN-01` 与 `A-01-L2` 存在，在 PostgreSQL 写入 1 条任务组 `TG-001` 和 4 条有序子任务：`T-01`（空车开往 `IN-01`）→ `T-02`（在 `IN-01` 伸叉取托盘 `CAR-88`）→ `T-03`（载货开往 `A-01-L2` 接近点并提前举升）→ `T-04`（放货缩叉并绑定库位）。写库成功后向 `Redis Stream` 发送一条轻量通知 `GROUP_CREATED`。
3. **调度执行**：后台的 `rcs-dispatch` 毫秒级收到通知，从 PostgreSQL 领出 `T-01`，通过 `Redis Lua` 锁住沿途路段和网格，调用 `rcs-vda`（9097）向 1 号叉车发单。
4. **车端闭环与回调**：`rcs-vda` 通过 `MQTT` 下发指令并接收车辆上报，过滤冗余心跳后经 gRPC 流把到位变化实时推给 `rcs-dispatch`。4 个步骤接力完成后，`rcs-dispatch` 把 `CAR-88` 绑定到 `A-01-L2`，并通过 Outbox 事件台账按顺序回调 FMS，同步更新 FMS 的载具库位投影。

### 1.2 实际运行服务、端口与微服务治理

| 服务名称 | 源码目录 | 二进制名 | 监听端口 | 核心职责 |
|---|---|---|---|---|
| `gateway` | `gateway-api/` | `rcs-gateway` | `8110` | 唯一对外 HTTP 入口，聚合 4 个 gRPC 服务路由、Bearer Token 鉴权、`/rcs/*` 主数据限流（60 次/分，超限 HTTP 429）、50 MB 请求体上限、`boardproxy` 调度只读代理及静态文件托管 |
| `agv` | `rpc/agv` | `rcs-agv` | `9094` | 设备型号、车辆档案、载具档案及多品牌告警/状态字典维护，调用 `rcs-map` 校验地图引用并向 FMS 推送载具投影 |
| `map` | `rpc/mapx` | `rcs-map` | `9095` | 地图拓扑、货架库位模型与版本快照管理，基于 Redis 提供地图并发编辑会话锁，与 FMS 同步站点和库位快照 |
| `orchestrator` | `rpc/orchestrator` | `rcs-orchestrator` | `9096` | 场景模板与任务组编排，负责任务组创建、挂起、继续、取消与重试，提交后向 `Redis Stream` 发布任务生命周期事件 |
| `vda` | `rpc/vda` | `rcs-vda` | `9097` | VDA5050 over MQTT 多品牌协议接入（仙工 / 海康 / 华睿），在协议层过滤冗余心跳并通过 `gRPC Server Streaming` 推送增量状态，执行叉车机构动作控制 |
| `dispatch` | `rpc/dispatch` | `rcs-dispatch` | 无对外 gRPC 端口（本机 `127.0.0.1:19110`） | 事件驱动持久化工作流内核：消费 `Redis Stream` 与 `gRPC` 增量流，单车 Actor 协程推进，结合单事务收尾、乐观锁 `version`、Redis Lua 锁、故障自愈、Outbox 回调与 `/healthz` 心跳探针 |

**框架与微服务治理要点：**
- **服务注册与自定义发现（`common/nacosx`）**：手写基于 Nacos 的 gRPC 自定义 `resolver`（支持 `nacos://rcs-agv` 等动态发现与上下线推送），并处理了容器主机名 `nacos:9848` 被 `nacos://` 协议名劫持的建连问题。
- **统一拦截器与参数校验（`common/errorx`）**：全部 gRPC 服务端挂载 `errorx.UnaryServerInterceptor`，统一执行 `buf/validate` 参数校验与业务错误码转换。
- **框架内置保护（`go-zero`）**：内部 `zrpc` 客户端默认启用 Google SRE 自适应熔断器与 P2C 负载均衡，网关 `rest` 服务默认具备 CPU 自适应过载保护和路由级超时控制。

---

## 2. 五大核心亮点架构图与仓储场景详解

下面 5 节与简历中的 5 条亮点逐一对应。

### 2.1 事件驱动持久化工作流引擎

```mermaid
flowchart TD
    Boot["启动 recoverRuns: 从 PG 与车端快照重建在途态"]

    subgraph Producers["1. 上游事件源"]
        Orch["rcs-orchestrator 建组 / 取消 / 继续 / 重试"]
        Vda["rcs-vda MQTT 协议层变化过滤"]
    end

    subgraph Transport["2. 事件传输层"]
        Stream["Redis Stream (Consumer Group + XACK / XAUTOCLAIM)"]
        GrpcStream["vdastream gRPC 增量流 (WatchStates)"]
    end

    subgraph Engine["3. rcs-dispatch 工作流执行内核"]
        Consumer["loopTaskStream + loopVdaStateStream"]
        Actors["ActorHub 单车状态机 goroutine (专属 channel)"]
        Kick["kickCh 即时唤醒 + 低频看门狗"]
        Exec["ExecutorRegistry (ThirdParty / InPlace / VdaMove)"]
    end

    Boot --> Engine
    Orch -->|"XADD 轻量通知"| Stream --> Consumer
    Vda -->|"stateChanged 过滤"| GrpcStream --> Consumer
    Consumer --> Actors --> Kick --> Exec
```

**核心概念对应关系（工作流视角）：**
- **工作流定义** = 场景模板（`rcs_scene`），定义步骤顺序、条件分支（`branch_edges`）和动作参数。
- **工作流实例** = 任务组（`rcs_task_group`）+ Redis 上下文变量池（`GroupVars`）。
- **工作流节点** = 子任务（`rcs_task`），按同组 `priority` 与 `id` 严格串行推进，支持条件分支跳过、单步挂起与继续、失败重试。
- **节点执行插件** = 可插拔 `StepExecutor`（`executor.go`），分别适配 VDA 车辆移动、原地机构动作和第三方平台调度。

**仓储场景例子：**
1. **正常入库接力（`TG-001`）**：`rcs-orchestrator` 把 `TG-001` 和 4 条子任务写进 PostgreSQL 后，往 `rcs:stream:task_events` 写入一条极短的 `GROUP_CREATED` 通知。`rcs-dispatch` 里的 `loopTaskStream` 用 `XREADGROUP BLOCK` 毫秒级收到通知，调用 `Kick()` 唤醒内核，从 PostgreSQL 按顺序领出第一步 `T-01` 发给 1 号叉车。1 号叉车到达 `IN-01` 后，`rcs-vda` 过滤掉每秒重复心跳，通过 `WatchStates` gRPC 流立刻把“已到点且停车”的增量帧推给 1 号车的专属 `VehicleActor` 协程，驱动 `T-01` 收尾并无缝领出第二步 `T-02`（取货），无需等待 2 秒定时扫表。
2. **中途紧急取消**：假如 1 号叉车正背着 `CAR-88` 走 `T-03`，仓库管理员发现货架 `A-01-L2` 临时检修，在页面点「取消 `TG-001`」。编排服务更新库表并向 Redis Stream 写入 `GROUP_CANCELLED`，调度内核立刻通过 `ActorHub` 命中 1 号车在途任务，直接下发 `cancelOrder` 让车就地停稳并放锁。
3. **崩溃防丢消息**：假如调度刚从 Redis Stream 读出 `GROUP_CREATED`、还没来得及 `XACK` 就进程重启，消息留在消费组的 Pending 列表里。重启后 `loopTaskStream` 定期调用 `XAUTOCLAIM` 重新认领超过 15 秒未确认的消息再处理一遍，配合数据库条件抢占保持幂等。

---

### 2.2 单事务状态跃迁与崩溃恢复保障

```mermaid
flowchart TD
    Done["子任务到达终点 / 动作完成 / 触发暂停"]

    subgraph Tx["PostgreSQL 单事务 (SettleTaskTx)"]
        S1["1. 更新 rcs_dispatch_run 为终态 (DONE / FAILED)"]
        S2["2. 终态守卫更新 rcs_task + 乐观锁 version = version + 1"]
        S3["3. 处理条件分支跳过与点位排队名额释放"]
        S4["4. 推进或挂起 rcs_task_group (version + 1) + 终态解除车辆锁"]
        S5["5. 同事务写入 rcs_fms_task_event Outbox 台账"]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    Post["事务提交后执行外部副作用"]
    RelLock["释放 Redis 路段租约"]
    NextStep["组未结束且未挂起 -> Kick() 毫秒级拉起下一段"]

    subgraph Guard["单实例崩溃恢复与存活探针"]
        Recover["启动 recoverRuns: 读在途记录 + 车端位置重建态与租约"]
        Graceful["SIGTERM 优雅停机: 停止派新单, 等当前写库完成后退出"]
        Health["/healthz 心跳探针 (19110): 主循环超 60s 无心跳返 503 触发容器重启"]
    end

    Done --> S1
    S5 --> Post
    Post --> RelLock
    Post --> NextStep
```

**仓储场景例子：**
1. **断电崩溃零脏数据**：1 号叉车在 `A-01-L2` 刚完成最后一步 `T-04` 放货。如果按老写法分 6 次独立 SQL 写入，刚写完 `T-04 = 已完成` 服务器就断电，重启后就会出现“4 条子任务全完成了，但任务组 `TG-001` 还卡在执行中、1 号叉车还被锁着接不了新单”的僵局。改为 `SettleTaskTx`（`rpc/dispatch/internal/store/settle_tx.go`）后，这 5 步都在同一个数据库事务内原子提交，断电要么全提交成功、要么全回滚由重启后的 `recoverRuns` 重新收尾，绝不留下半截脏状态。
2. **跨服务并发写表保护**：假如 `T-04` 收尾写「已完成」的同一毫秒，管理员在编排页面点了「取消 `TG-001`」，数据库依靠终态守卫（`status NOT IN 终态`）与乐观锁 `version = version + 1` 保证已完成的放货任务不会被取消覆盖。
3. **进程假活自动拉起**：主循环每完成一轮推进都会刷新原子时间戳 `lastTickUnix`，容器探针定期请求 `127.0.0.1:19110/healthz` 检查心跳和数据库连通性，一旦主循环异常停滞即返回 503，由容器守护自动重启并走 `recoverRuns` 接管全部在途叉车。

---

### 2.3 集中资源仲裁与 Redis Lua 分布式锁

```mermaid
flowchart TD
    Coord["TrafficCoordinator 集中资源仲裁层"]

    subgraph Seg["路段租约锁 (RedisStore)"]
        DKey["Key: prefix:seg:map:segment"]
        DAcq["acquireScript: 键空或同任务重连 -> SET PX"]
        DRen["renewScript: 校验 bootID-seq 令牌 -> PEXPIRE"]
        DRel["releaseScript: 校验令牌匹配 -> DEL"]
        DKey --> DAcq --> DRen --> DRel
    end

    subgraph Grid["批量网格锁 (RedisGridStore)"]
        GKey["Hash Key: prefix:grid:map"]
        G1["acquireAllScript 阶段1: 全量校验无他车占用"]
        G2["acquireAllScript 阶段2: 批量 HSET 写入过期时刻"]
        GRel["gridReleaseScript: 校验 owner 匹配后 HDEL"]
        GKey --> G1 --> G2 --> GRel
    end

    subgraph Map["地图编辑锁 (EditLockModel)"]
        MKey["Key: prefix:map:edit:mapID (TTL 5m)"]
        MStatus["GetMapLockStatus: 命中 token 顺带 Lua 续期"]
        MSave["SaveMapConfig: 校验 token 一致后写库"]
        MRel["Release: Lua 解析 JSON 校验 token 后 DEL"]
        MKey --> MStatus --> MSave --> MRel
    end

    Coord --> DKey
    Coord --> GKey
    Coord --> MKey
```

**仓储场景例子：**
1. **窄巷道会车与进程重启防误删（路段租约锁 `redis.go`）**：1 号叉车正走 `T-03` 驶入主通道 `SEG-A1`，`TrafficCoordinator` 在 Redis 写入值 `AGV-01/ORD-1\x1f<bootID>-12\x1f+1`。此时 2 号叉车想对向进入 `SEG-A1`，`acquireScript` 看到键已存在直接拒绝，2 号车停在路口等待。如果 1 号车驶出并释放锁后、之前因为网络延迟滞后的旧续期请求才到达，`renewScript` 发现键已不存在或归属令牌不匹配，绝不会把已释放的锁重新建出来，避免误锁通道。
2. **车身占多格全成或全败（批量网格锁 `redis_grid.go`）**：1 号叉车背着托盘 `CAR-88` 在转弯处一共覆盖 6 个 500mm 网格。如果逐格加锁，锁到第 4 格发现被停在旁边的 3 号车占着，前 3 格就会留成垃圾锁。通过单 Hash 键 + `acquireAllScript` 两阶段原子脚本，先全量检查 6 个格都没过期冲突，全部空闲才一次 `HSET` 写入，一格被占就全都不占。
3. **多人同时编辑仓库地图防覆盖（地图编辑锁 `editlock.go`）**：运维小王打开 1 号仓地图画布调整 `A-01-L2` 坐标时，后端发给他一把 UUID `token` 存入 Redis（TTL 5 分钟）。运维小李同时打开这张图时只能只读查看，页面提示「小王正在编辑」。小王编辑期间页面轮询锁状态时，后端用 Lua 核对 `token` 一致后顺带续期 5 分钟；点击保存时再次校验请求头 `X-Map-Lock-Token` 匹配才允许写入 PostgreSQL。

---

### 2.4 长耗时异步执行与故障分级自愈

```mermaid
sequenceDiagram
    participant Stream as 事件流
    participant Engine as rcs-dispatch
    participant PG as PostgreSQL
    participant Mech as 异步 goroutine
    participant VDA as rcs-vda / 叉车

    Stream->>Engine: 1. GROUP_CREATED 即时唤醒
    Engine->>PG: 2. AssignAndMarkExecuting (version+1)
    Engine->>VDA: 3. SendOrder (递增 orderUpdateId)

    par 异步长耗时机构动作
        Engine->>Mech: 4. startMechRun (context.WithCancel)
        Mech->>VDA: ExecuteMechanism 分步执行举升与伸缩
        Mech->>PG: 每步持久化 action_progress 与 DI 快照
        Mech-->>Engine: 完成后回写状态并 Kick() 唤醒
    and 增量状态推送
        VDA-->>Stream: 过滤心跳后经 WatchStates 推送变化帧
    end

    alt 通道受阻触发旧单冲突或请求新 base
        Engine->>VDA: 5. startCancelResend 发送 cancelOrder
        Engine->>Engine: 非阻塞采样停稳后递增 orderSeq 重发
    end

    Engine->>PG: 6. SettleTaskTx 单事务终态 + 推进组 + 解锁 + Outbox
    Engine->>Engine: 7. 释放 Redis 租约并 Kick() 派发下一段
```

**仓储场景例子：**
1. **长耗时举升不阻塞其他叉车（`mechanism.go` / `moving.go`）**：1 号叉车在 `A-01-L2` 执行放货（`T-04`），货叉从地面升到 2 层、前移伸叉、放托盘、缩叉、降叉一整套动作要花 40 秒。调度内核把这 40 秒交给独立 `goroutine`（`mechRun`）执行，自己继续给 2 号、3 号叉车派单和续期路段租约；每完成一步就把进度和车端传感器 DI 快照存进 `rcs_task.action_progress`，全部做完瞬间调用 `Kick()` 唤醒收尾。如果 40 秒期间操作员拍下急停，`context.WithCancel` 立刻中止后续动作，并在超时或中止时自动清理选位 DO 信号。
2. **通道临时挡路后的非阻塞重发（`cancelresend.go`）**：1 号叉车走 `T-03` 到半路，有个临时托盘挡在通道口触发激光避障，车停住并上报 `newBaseRequest=true`（或旧单冲突码 `90006`）。调度向 1 号车发 `cancelOrder` 后，进入 `cancelResendState` 非阻塞状态机，完全不卡住调度主循环；工人搬走障碍物、调度连续两次采样到车位移小于 50mm 且 `driving=false` 确认停稳后，递增全局单调的 `orderUpdateId`（防止序号回退被车端拒收），从车前方最近的节点续发剩余路线。
3. **故障分级自动恢复（`recovery.go`）**：如果 1 号车因 Wi-Fi 闪断离线或避障报警导致任务暂停，`classifyPauseReason` 判定为**环境故障**；恢复循环监测到车辆重新在线、处于自动模式且报警消除后，自动把 `T-03` 重置为「待下发」重新派发。相反，如果暂停原因是「库位 `A-01-L2` 没配层高」这类**配置数据故障**，系统严格拦截自动恢复，留在暂停态等待运维补齐配置后人工点重试，防止无限失败刷屏。

---

### 2.5 事务性 Outbox 与跨系统最终一致

```mermaid
flowchart TD
    Change["T-04 放货完成: 载具 CAR-88 绑定至库位 A-01-L2"]

    subgraph EventPath["链路 A: Outbox 事件台账 (eventSink)"]
        E1["同事务写入 rcs_fms_task_event (唯一去重 + 组内 sequence)"]
        E2["非阻塞 kickCh 即时唤醒投递协程"]
        E3["按 sequence 严格保序 POST 回调 FMS"]
        E4["FMS 暂不可达 -> 按 1s / 2s / 4s 指数退避重试"]
        E1 --> E2 --> E3 --> E4
    end

    subgraph CarrierPath["链路 B: 载具库位权威对账 (fms_carrier_storage)"]
        C1["rcs_carrier 写入本地权威位置 A-01-L2 与 bound_at"]
        C2["复用连接池 PUT 推送 FMS 内部投影接口"]
        C3["失败不回滚本地状态, 交由防重入异步协程定时补推"]
        C4["推送成功执行 MarkCarrierFMSSyncedCAS (校验 bound_at)"]
        C1 --> C2 --> C3 --> C4
    end

    Change --> E1
    Change --> C1
```

**仓储场景例子：**
假设 1 号叉车刚刚把 `CAR-88` 稳稳放到货架 `A-01-L2` 上，正好赶上 FMS 服务器发版重启，HTTP 接口断开 10 秒：
1. **链路 A（任务进度回调不丢、不乱序，`events.go`）**：
   - `T-04` 完成时，事件台账 `rcs_fms_task_event` 已在同一个数据库事务里记下了 `TASK_COMPLETED`（序号 5）和整组 `COMPLETED`（序号 6），并靠唯一键 `(task_group_code, status, task_code, detail_key)` 防重。
   - 投递协程尝试 POST 给 FMS 失败，按 1 秒、2 秒、4 秒指数退避重试；由于投递 SQL 严格只取同组最小未送达序号，序号 5 没送达前绝不会先把序号 6 发给 FMS，等 FMS 重启恢复后，FMS 会严格按先子任务完成、后整组完成的顺序收到全部回调。
2. **链路 B（载具库位同步不回滚、防并发覆盖，`fms_carrier_storage.go`）**：
   - 货已经真实放在 `A-01-L2` 货架上了，RCS 作为权威源绝不会因为 FMS 连不上就把本地库位回滚成“未放货”。
   - 独立对账协程（带 `carrierSyncRunning` 防重入锁与 30 秒超时隔离）每隔 2 秒扫描未同步记录并复用连接池补推给 FMS 的内部投影接口。
   - 假设对账协程刚把“在 `A-01-L2`（时间 `t1`）”推给 FMS 耗时 2 秒，这 2 秒内仓库又发了一笔紧急出库把 `CAR-88` 取走了（本地 `bound_at` 更新成了 `t2`）。对账协程收到 HTTP 200 后执行 `MarkCarrierFMSSyncedCAS`（`WHERE carrier_code = 'CAR-88' AND bound_at = t1`），影响行数为 0，不会把 `t2` 的新出库状态误标为已同步，下一轮对账会自动把最新出库状态补推给 FMS，保证两边最终一致。

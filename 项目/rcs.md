# RCS 移动机器人调度控制系统架构与核心功能设计

## 1. 整体架构与功能描述

### 1.1 系统整体架构

RCS（Robot Control System）基于 `go-zero` 构建，实际运行由 6 个核心服务组成：统一网关 `rcs-gateway`、4 个注册到 `Nacos` 的业务与协议 gRPC 服务（`rcs-agv`、`rcs-map`、`rcs-orchestrator`、`rcs-vda`），以及事件驱动调度执行内核 `rcs-dispatch`。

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
        PG["PostgreSQL"]
        Redis["Redis (Stream / 选主 / Lua锁)"]
        Broker["MQTT Broker (1883)"]
    end

    Robots["多品牌车辆 / agvsim 仿真车队"]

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
    Dispatch <-->|"消费 / 选主 / 锁"| Redis
    Dispatch <-->|"gRPC 指令与增量流"| Vda
    Dispatch -->|"回调与对账"| Client

    Vda <--> Broker <--> Robots
```

**整体流转讲解（一条搬运任务怎么跑通全系统）：**
1. **入口接入**：前端门户、FMS 或第三方系统只访问唯一入口 `rcs-gateway`（8110 端口）。网关通过 `Nacos` 找到后端 4 个 gRPC 服务地址，并统一做 Bearer Token 校验、内部令牌校验和跨域处理。
2. **建组与数据校验**：FMS 发起搬运请求后，网关把请求转给 `rcs-orchestrator`（9096）。编排服务根据场景模板展开任务组和有序子任务，顺带调 `rcs-map` 校验点位是否合法，然后写入 PostgreSQL，并往 `Redis Stream` 写一条 `GROUP_CREATED` 事件通知调度内核。
3. **事件驱动执行**：后台的 `rcs-dispatch` 收到事件后立即唤醒，抢占任务组里第一条待执行子任务，通过 `Redis Lua` 申请资源锁，再经 gRPC 调用 `rcs-vda`（9097）向车端下发指令。
4. **车端通信与实时反馈**：`rcs-vda` 通过 `MQTT Broker` 把指令发给物理车辆或 `agvsim` 仿真车，同时持续接收车辆上报的 `state` 和 `connection` 报文。`rcs-vda` 过滤掉重复心跳，把有效变化通过 gRPC 流实时推回 `rcs-dispatch`，驱动下一段执行。
5. **外部同步与监控**：任务状态推进后，`rcs-dispatch` 通过 Outbox 事件台账按顺序回调 FMS，并把载具库位变化异步同步给 FMS；前端看板查队列、锁格和心跳状态时，由网关的 `boardproxy` 白名单代理转发到本机 `rcs-dispatch`（19110），调度进程不直接对外暴露端口。

### 1.2 实际运行服务与端口划分

| 服务名称 | 源码目录 | 二进制名 | 监听端口 | 核心职责 |
|---|---|---|---|---|
| `gateway` | `gateway-api/` | `rcs-gateway` | `8110` | 唯一对外 HTTP 入口，聚合 `agvapi` / `codeapi` / `mapapi` / `orchestratorapi` / `vdaapi` 路由、Bearer Token 全局鉴权、静态文件托管、`/rcs/*` 主数据拉取与限流、`boardproxy` 调度只读代理及优雅自退重启 |
| `agv` | `rpc/agv` | `rcs-agv` | `9094` | 设备型号、车辆档案、载具类型与载具绑定管理，多品牌告警字典与状态字典维护（同时承接 `codeapi`），调用 `rcs-map` 校验地图引用并向 FMS 推送载具投影 |
| `map` | `rpc/mapx` | `rcs-map` | `9095` | 地图配置与版本快照、点位与货架库位模型、多品牌地图导入导出与激光底图管理，基于 Redis 提供地图并发编辑会话锁，与 FMS 同步站点和库位快照 |
| `orchestrator` | `rpc/orchestrator` | `rcs-orchestrator` | `9096` | 业务场景模板、第三方节点配置、机构与运动档案管理，负责任务组（`rcs_task_group`）与子任务（`rcs_task`）的创建、暂停、继续与重试，提交后向 `Redis Stream` 发布任务生命周期事件 |
| `vda` | `rpc/vda` | `rcs-vda` | `9097` | VDA5050 over MQTT 多品牌协议接入（仙工 / 海康 / 华睿），在协议层过滤冗余心跳并通过 `gRPC Server Streaming` 推送增量状态，维护告警中文映射、执行机构动作控制与高频原始报文日志治理 |
| `dispatch` | `rpc/dispatch` | `rcs-dispatch` | 无对外 gRPC 端口（本机 `127.0.0.1:19110`） | 事件驱动调度执行内核：消费 `Redis Stream` 与 `gRPC` 增量状态流，以单车 Actor 协程与集中资源仲裁推进任务，结合 Redis 租约选主、单事务收尾（`SettleTaskTx`）、乐观锁 `version`、故障自愈、Outbox 保序回调、CAS 载具对账及 `/healthz` 心跳探针 |

---

## 2. 核心功能具体实现架构图与讲解

### 2.1 事件驱动任务执行引擎与主备高可用

```mermaid
flowchart TD
    Lease["leader.Elector 选主: SET NX PX 15s + Lua 5s 续期"]

    subgraph Producers["1. 上游事件源"]
        Orch["rcs-orchestrator 建组 / 取消 / 继续 / 重试"]
        Vda["rcs-vda MQTT 协议层变化过滤"]
    end

    subgraph Transport["2. 事件传输层"]
        Stream["Redis Stream (Consumer Group + XACK / XAUTOCLAIM)"]
        GrpcStream["vdastream gRPC 增量流 (WatchStates)"]
    end

    subgraph Engine["3. rcs-dispatch 事件驱动内核"]
        Consumer["loopTaskStream + loopVdaStateStream"]
        Actors["ActorHub 单车状态机 goroutine (专属 channel)"]
        Kick["kickCh 即时唤醒 + 低频看门狗"]
        Exec["ExecutorRegistry (ThirdParty / InPlace / VdaMove)"]
        Coord["TrafficCoordinator (Redis Lua 租约锁 + 批量格锁)"]
    end

    subgraph Commit["4. 原子提交与存活观测"]
        Tx["SettleTaskTx 单事务提交 + version 乐观锁 + Outbox"]
        Health["/healthz 心跳探针 (19110)"]
    end

    Lease -->|"获租约后 recoverRuns 启动"| Engine
    Orch -->|"XADD"| Stream
    Vda -->|"stateChanged"| GrpcStream
    Stream --> Consumer
    GrpcStream --> Consumer
    Consumer --> Actors --> Kick
    Kick --> Exec --> Coord
    Exec --> Tx
    Tx -->|"NextStepReady"| Kick
    Kick --> Health
```

**详细讲解（按 4 层从上往下看）：**

- **主备选主（`rpc/dispatch/internal/leader/elector.go`）**：
  进程启动时先用 `SET rcs:dispatch:leader <bootID> NX PX 15000` 抢占 Redis 租约。只有拿到租约的实例才成为主节点，先执行 `recoverRuns` 从 PostgreSQL 恢复重启前未跑完的在途任务，再启动整个调度内核；后台每 5 秒跑一次 Lua 续期脚本确认租约仍属于自己。备节点处于待命状态，主节点宕机后 15 秒内自动抢占租约接管。
- **第 1–2 层：事件源与传输层（`common/taskevent`、`common/vdastream`）**：
  以前靠每 2 秒定时查数据库拉任务，建组、取消或段间衔接都要白白等 1–2 秒。现在分为两条实时事件通道：
  1. **任务控制事件走 Redis Stream**：`rcs-orchestrator` 在数据库写入成功后执行 `XADD` 发布 `GROUP_CREATED` / `GROUP_CONTINUED` / `GROUP_CANCELLED` / `TASK_RETRIED`。`rcs-dispatch` 用 Consumer Group 阻塞读取（`XREADGROUP BLOCK`），处理完手动 `XACK`。如果进程崩溃导致消息没来得及 `XACK`，重启或切主后 `XAUTOCLAIM` 会自动认领超时 Pending 消息，保证消息不丢。
  2. **车端状态事件走 gRPC Server Streaming**：`rcs-vda` 收到车辆 MQTT 报文后先做变化过滤，只有关键状态变动才通过 `WatchStates` 推送给 `rcs-dispatch`，省去高频轮询。
- **第 3 层：事件驱动内核（`actor.go`、`executor.go`、`coordinator.go`、`event_loop.go`）**：
  1. `loopTaskStream` 和 `loopVdaStateStream` 收到事件后，按车号丢进 `ActorHub`。每台车都有自己独立的 `goroutine` 和专属缓冲 `channel`，本车的车端上报、外部取消指令全部按顺序处理，一台车卡住不会阻塞别的车。
  2. 需要派发新任务或推进下一段时，往容量为 1 的 `kickCh` 塞入信号，主循环立刻唤醒执行；定时器只作低频看门狗（处理超时和异常巡检）。
  3. 具体发单走可插拔的 `ExecutorRegistry`（按任务类型自动匹配第三方 RCS、原地机构动作或 VDA 车辆移动执行器）；需要占用共享路段或网格时，统一经 `TrafficCoordinator` 操作 Redis Lua 锁。
- **第 4 层：单事务提交与心跳探针（`settle_tx.go`、`gridlock_http.go`）**：
  1. 子任务收尾走 `SettleTaskTx`，把在途表终态、子任务状态与乐观锁 `version + 1`、任务组推进、终态车辆解锁以及 Outbox 事件写进**同一个 PostgreSQL 事务**，崩溃要么全成、要么全回滚，不会出现“子任务完了但组还卡在执行中”的半截数据。
  2. 事务提交后如果任务组还有下一段，直接调 `Kick()` 毫秒级拉起下一段；同时主循环每次完成推进都会刷新 `lastTickUnix`，`/healthz` 探针发现超时无心跳就返回 `503`，触发容器自动重启。

---

### 2.2 Redis Lua 分布式锁体系

```mermaid
flowchart TD
    Root["Redis Lua 分布式锁体系"]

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

    Root --> DKey
    Root --> GKey
    Root --> MKey
```

**详细讲解（三把锁分别解决什么问题）：**

1. **路段租约锁（`rpc/dispatch/internal/traffic/redis.go`）**：
   - **存什么**：键是 `<prefix>:seg:<地图>:<路段>`，值用不可见字符 `\x1f` 拼出 `车号/订单号 + bootID-序号 + 方向`。
   - **为什么加 `bootID` 和版本号**：进程重启后如果旧进程有延迟到达的续期或释放请求，令牌对不上会被 Lua 脚本直接拒绝；同时匹配前缀带结尾分隔符 `\x1f`，防止令牌 `"1"` 误匹配 `"10"`。
   - **为什么续期和加锁写成两个脚本**：`acquireScript` 在键不存在时会新建锁；`renewScript` 只在键仍存在且值属于自己时才 `PEXPIRE`。如果混用，先驶出的车可能会把刚释放的锁又重新建回来，导致后车永远拿不到锁。
2. **批量网格原子锁（`rpc/dispatch/internal/traffic/redis_grid.go`）**：
   - **解决什么问题**：一台车在地图上同时覆盖多个网格，如果逐个加锁，占到一半失败就容易留下残余锁或与别车部分重叠。
   - **怎么做**：把同一张图的所有网格放进一个 Redis Hash 键，每个 field 的值里自带毫秒级过期时间戳。`acquireAllScript` 分两步在单次 Lua 执行内完成：先遍历全部目标网格，只要有一格未过期且被他车占用就立刻返回 `0`（一格都不占）；全部空闲才统一 `HSET` 写入，保证全成或全败。
3. **地图并发编辑锁（`rpc/mapx/internal/model/editlock.go`）**：
   - **解决什么问题**：防止两个运维人员同时编辑并保存同一张地图，互相覆盖拓扑。
   - **怎么做**：进入编辑时分配随机 UUID `token` 写入 Redis（TTL 5 分钟）。前端定时轮询 `GetMapLockStatus` 查看锁状态时，后端通过 Lua 脚本校验 `token` 一致后顺带把锁延长 5 分钟，省去单独的心跳接口；最终点击保存时再次校验请求头 `X-Map-Lock-Token` 与当前锁一致才允许写库。

---

### 2.3 异步动作编排、非阻塞重发与故障自愈时序

```mermaid
sequenceDiagram
    participant Stream as 事件流
    participant Engine as rcs-dispatch
    participant PG as PostgreSQL
    participant Mech as 异步 goroutine
    participant VDA as rcs-vda / 车端

    Stream->>Engine: 1. GROUP_CREATED 即时唤醒
    Engine->>PG: 2. AssignAndMarkExecuting (version+1)
    Engine->>VDA: 3. SendOrder (递增 orderUpdateId)

    par 异步长耗时动作
        Engine->>Mech: 4. startMechRun (context.WithCancel)
        Mech->>VDA: ExecuteMechanism 分步执行并等 DI
        Mech->>PG: 持久化 action_progress 与 DI 快照
        Mech-->>Engine: 写完成状态并 Kick() 立即唤醒
    and 增量状态推送
        VDA-->>Stream: 过滤心跳后经 WatchStates 推送变化帧
    end

    alt 车端旧单冲突或请求新 base
        Engine->>VDA: 5. startCancelResend 发送 cancelOrder
        Engine->>Engine: 非阻塞采样停稳后递增 orderSeq 重发
    end

    Engine->>PG: 6. SettleTaskTx 单事务终态 + 推进组 + 解锁 + Outbox
    Engine->>Engine: 7. 释放 Redis 租约并 Kick() 派发下一段
```

**详细讲解（按编号 1 → 7 走一遍执行过程）：**

1. **步骤 1–3（抢单与下发）**：收到 `GROUP_CREATED` 事件后，`rcs-dispatch` 用条件更新 `AssignAndMarkExecuting`（`WHERE id = $3 AND status = '待下发'` 并递增 `version`）安全抢占任务，然后给 `rcs-vda` 发单。调度器维护全局单调递增的 `orderUpdateId`，防止发出小于等于历史序号的订单被车端协议拒收。
2. **步骤 4（长耗时动作异步化，`mechanism.go` / `moving.go`）**：叉车举升、伸叉等动作一套下来要几十秒，放进调度主循环同步等待会把全车队都卡住。调度器起一条独立 `goroutine`（`mechRun`）并用 `context.WithCancel` 管理超时和取消；每完成一步就往 `rcs_task.action_progress` 写一次进度和当时车端 DI 电平快照（方便异常恢复时核对机构停在哪），全部做完后立刻调用 `Kick()` 唤醒主循环推进，不需要干等下一次巡检。
3. **步骤 5（非阻塞停稳重发，`cancelresend.go`）**：如果车端报旧单冲突或半途请求新路线（`newBaseRequest`），先发一条 `cancelOrder` 取消旧单，把任务挂入 `cancelResendState` 状态机，**不原地阻塞等车停**。后续收到车辆增量状态时采样位置，连续两次位移小于 50mm 且 `driving=false` 就确认已停稳，递增 `orderSeq` 从前向最近节点重新发单（保证车辆只前进不倒退）。
4. **故障分级自愈（`recovery.go`）**：任务异常暂停时，`classifyPauseReason` 把原因分成两类——环境类（离线、无定位、报警、动作超时、急停复位后可继续）与配置数据类（配置缺失、数据不完整、外部订单冲突，必须人工处理）。恢复循环校验在线、自动模式、无阻断报警、急停已复位后，自动把环境类暂停任务重置为 `待下发` 重新调度。
5. **步骤 6–7（原子收尾与无缝接力）**：任务结束后先调 `SettleTaskTx` 在单事务内提交全部数据库变更，提交成功再释放 Redis 租约；如果同组还有下一段子任务，马上 `Kick()` 触发下一段派发。

---

### 2.4 跨系统最终一致与 MQTT 高频日志治理

#### 跨系统最终一致（RCS 与 FMS 双链路同步）

```mermaid
flowchart TD
    Change["任务状态跃迁 / 载具入库出库绑定"]

    subgraph EventPath["链路 A: Outbox 事件台账 (eventSink)"]
        E1["kickCh 即时唤醒"]
        E2["rcs_fms_task_event (唯一去重 + 组内 sequence)"]
        E3["按 sequence 严格保序 POST 回调 FMS"]
        E4["失败按 1s / 2s / 4s 指数退避重试"]
        E1 --> E2 --> E3 --> E4
    end

    subgraph CarrierPath["链路 B: 载具库位对账 (fms_carrier_storage)"]
        C1["rcs_carrier 写入本地权威位置与 bound_at"]
        C2["复用连接池 PUT 推送 FMS 内部投影接口"]
        C3["失败由防重入异步协程定时补偿"]
        C4["MarkCarrierFMSSyncedCAS 按 bound_at 标记"]
        C1 --> C2 --> C3 --> C4
    end

    Change --> E1
    Change --> C1
```

**详细讲解：**
- **链路 A：任务事件回调（`rpc/dispatch/internal/sched/events.go`）**
  - **怎么防漏和防重**：任务状态变化分散在派单、取消、重试、收尾等多个地方，逐点发 HTTP 很容易漏发或发重。系统改为把所有应发事件写入 PostgreSQL 台账表 `rcs_fms_task_event`，表上建了唯一去重键 `(task_group_code, status, task_code, detail_key)`，重复写入自动忽略，进程重启也不会丢事件。
  - **怎么保证顺序**：同一个任务组的事件按 `sequence` 递增编号，投递查询只取每组序号最小的未送达记录——前一条还在重试时，同组后面的事件绝不插队。失败按 1 秒、2 秒、4 秒指数退避重试。
- **链路 B：载具库位同步（`rpc/dispatch/internal/sched/fms_carrier_storage.go`）**
  - **谁是权威源**：物理搬运由 RCS 执行，因此 RCS 是载具位置的唯一权威源，FMS 只保存只读投影。放货更新本地库位后复用连接池尝试即时推送；如果 FMS 暂时不可达，**绝不回滚本地已经完成的搬运状态**，交给独立对账协程（带 `carrierSyncRunning` 防重入互斥和 30 秒超时）定期补推。
  - **为什么回写同步位点要用 CAS**：假设协程拉到一条旧绑定去推 FMS，HTTP 耗时 2 秒期间这只载具又被搬到了新库位（`bound_at` 变新了）。如果直接按 `carrier_code` 标记已同步，就会把新位置误标成已同步。用 `MarkCarrierFMSSyncedCAS` 加上 `WHERE carrier_code = $1 AND bound_at = $2`，一旦期间有新变更，更新行数为 0，下一轮对账会自动把最新位置推给 FMS。

#### MQTT 多品牌设备接入与高频日志治理

```mermaid
flowchart TD
    Car["多品牌车端设备 (仙工 / 海康 / 华睿)"]
    Broker["MQTT Broker (state QoS 0 / connection QoS 1)"]
    Sub["rcs-vda Subscriber (5 段多前缀解析)"]
    Filter["stateChanged 变化过滤 (滤除冗余心跳)"]
    StreamOut["WatchStates gRPC 流推送至 rcs-dispatch"]
    Snap["内存与 Redis 快照 + 按品牌解析告警字典"]
    Raw["rawLogger: 主题过滤 / 采样 / 100 MB 轮转 / 15 GB 上限"]

    Car <--> Broker --> Sub
    Sub --> Filter --> StreamOut
    Sub --> Snap
    Sub --> Raw
```

**详细讲解：**
- **多品牌适配与 QoS 分级（`rpc/vda/internal/mqtt/topics.go`）**：不同厂商（仙工、海康、华睿）的 MQTT 主题前三段和告警编码各不相同。`Subscriber` 启动时按车辆档案加载各品牌前缀路由，收到报文后统一解析成内部毫米坐标和中文告警说明；高频 `state` 用 `QoS 0`（偶发丢一帧下一秒就覆盖），在线心跳 `connection` 与下行 `order` 用 `QoS 1` 保证送达。
- **协议层变化过滤（`rpc/vda/internal/mqtt/delta.go`）**：车辆静止待命时每秒也会发一条几乎一模一样的 `state` 报文。`stateChanged` 比对前后两帧，滤除纯心跳和小于 50mm 的定位抖动，只把真正有变化的增量帧经 `WatchStates` 推给 `rcs-dispatch`。
- **高频原始报文磁盘治理（`rpc/vda/internal/mqtt/rawlog.go`）**：车端 `state` 每秒一条且单条可达 6–200 KB，全量写文件一天能吃掉几十 GB 磁盘。`rawLogger` 默认只记录低频关键指令 `order` 和 `instantActions`，`state` 通过 `stateEveryN` 抽样写入；按「车号 + 日期」分文件，单文件超过 100 MB 自动轮转，目录总占用限制在 15 GB 以内并定期清理旧文件，避免把服务器磁盘写满。

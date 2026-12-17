# RCS 移动机器人调度控制系统架构与核心功能设计

## 1. 整体架构与功能描述

### 1.1 系统整体架构

RCS（Robot Control System）基于 `go-zero` 构建，实际运行由 6 个核心服务组成：统一网关 `rcs-gateway`、4 个注册到 `Nacos` 的业务与协议 gRPC 服务（`rcs-agv`、`rcs-map`、`rcs-orchestrator`、`rcs-vda`），以及后台调度执行内核 `rcs-dispatch`。各服务共享 PostgreSQL 业务库与 Redis 分布式锁/缓存层，`rcs-vda` 通过 `MQTT` 接入多品牌车端设备，多个服务按领域职责与外部 FMS 系统完成 HTTP 回调和状态同步。

```mermaid
flowchart TB
    subgraph Client["外部调用方"]
        Web["前端管理门户与监控看板"]
        FMS["FMS 仓储业务系统"]
        Third["第三方系统"]
    end

    subgraph Edge["接入与网关层"]
        GW["rcs-gateway (8110)"]
    end

    subgraph Registry["服务治理"]
        Nacos["Nacos 服务注册与发现 (8849)"]
    end

    subgraph Domain["业务域 gRPC 服务层"]
        Orch["rcs-orchestrator (9096) 场景编排与任务组"]
        Map["rcs-map (9095) 地图拓扑与库位"]
        Agv["rcs-agv (9094) 车辆载具与告警字典"]
    end

    subgraph Core["调度执行与协议接入层"]
        Dispatch["rcs-dispatch 调度执行内核 (本机观测口 19110)"]
        Vda["rcs-vda (9097) 多品牌协议接入"]
    end

    subgraph Infra["数据与中间件层"]
        PG["PostgreSQL 业务库与事件台账"]
        Redis["Redis 分布式锁 / 状态快照 / 变量池"]
        Broker["MQTT Broker (1883)"]
    end

    subgraph Device["车端设备"]
        Robots["多品牌物理车辆 / agvsim 仿真车队"]
    end

    Web --> GW
    FMS --> GW
    Third --> GW

    GW -.->|"服务发现"| Nacos
    GW -->|"gRPC"| Orch
    GW -->|"gRPC"| Map
    GW -->|"gRPC"| Agv
    GW -->|"gRPC"| Vda
    GW -->|"同机只读白名单代理 boardproxy"| Dispatch
    GW -->|"配置表与主数据读取"| PG

    Orch -->|"gRPC 点位引用校验"| Map
    Agv -->|"gRPC 地图引用校验"| Map

    Orch --> PG
    Orch <-->|"任务组变量池"| Redis
    Map --> PG
    Map <-->|"地图并发编辑锁"| Redis
    Agv --> PG

    Dispatch --> PG
    Dispatch <-->|"租约锁 / 网格锁 / 变量池 / 车态快照"| Redis
    Dispatch -->|"gRPC 下发指令与读态"| Vda
    Dispatch -->|"HTTP 事件回调与载具库位同步"| FMS

    Map -->|"HTTP 站点校验与库位同步"| FMS
    Agv -->|"HTTP 载具只读投影"| FMS
    Vda -->|"HTTP 货架基础信息同步"| FMS

    Vda --> PG
    Vda --> Redis
    Vda <-->|"MQTT 上下行报文"| Broker
    Broker <--> Robots
```

### 1.2 实际运行服务与端口划分

| 服务名称 | 源码目录 | 二进制名 | 监听端口 | 核心职责 |
|---|---|---|---|---|
| `gateway` | `gateway-api/` | `rcs-gateway` | `8110` | 唯一对外 HTTP 入口，聚合 `agvapi` / `codeapi` / `mapapi` / `orchestratorapi` / `vdaapi` 路由、Bearer Token 全局鉴权、静态文件托管、`/rcs/*` 主数据拉取与限流、`boardproxy` 调度只读代理及优雅自退重启 |
| `agv` | `rpc/agv` | `rcs-agv` | `9094` | 设备型号、车辆档案、载具类型与载具绑定管理，多品牌告警字典与状态字典维护（同时承接 `codeapi`），调用 `rcs-map` 校验地图引用并向 FMS 推送载具投影 |
| `map` | `rpc/mapx` | `rcs-map` | `9095` | 地图配置与版本快照、点位与货架库位模型、多品牌地图导入导出与激光底图管理，基于 Redis 提供地图并发编辑会话锁，与 FMS 同步站点和库位快照 |
| `orchestrator` | `rpc/orchestrator` | `rcs-orchestrator` | `9096` | 业务场景模板、第三方 HTTP 节点配置、机构与运动档案管理，负责任务组（`rcs_task_group`）与子任务（`rcs_task`）的创建、暂停、继续与重试，调用 `rcs-map` 校验点位并在 Redis 写入任务组变量池 |
| `vda` | `rpc/vda` | `rcs-vda` | `9097` | VDA5050 over MQTT 多品牌协议接入（仙工 / 海康 / 华睿），维护内存与 Redis 车辆实时快照、按品牌解析告警说明、执行机构 DO/DI 动作控制与高频原始报文日志治理 |
| `dispatch` | `rpc/dispatch` | `rcs-dispatch` | 无对外 gRPC 端口（本机 `127.0.0.1:19110`） | 后台调度执行内核：按周期抢占待下发子任务、管理 Redis Lua 分布式租约锁与批量网格锁、异步执行设备机构动作、运行非阻塞取消重发与故障自愈状态机、维护 FMS 事件台账回调与载具库位异步对账 |

### 1.3 核心功能描述

1. **统一网关聚合与入口治理（`rcs-gateway`）**
   - 聚合 4 个后端 gRPC 服务路由，自身通过 Nacos 发现上游实例且不注册自身；支持环境变量直连覆盖端点便于本地联调。
   - 对受保护业务入口（如 FMS 建任务组 `POST /api/task-groups/*`）施加全局 Bearer Token 校验，对 FMS 载具位置回调入口 `PUT /internal/v1/carriers/:code/location` 施加 `X-Rcs-Service-Token` 内部凭据校验。
   - 通过 `boardproxy` 仅对白名单只读路径（`/api/dispatch/{tasks,grid-locks,parking,order-messages,task-events}`）转发到同机 `rcs-dispatch` 的 `127.0.0.1:19110`，避免调度观测端口直接对外暴露。
2. **业务编排与任务状态管理（`rcs-orchestrator` + `rcs-dispatch`）**
   - `rcs-orchestrator` 统一管理场景模板与任务组生命周期，建组时展开有序子任务并写入 `rcs_task_group`、`rcs_task` 与 Redis 任务组变量池。
   - `rcs-dispatch` 通过 `AssignAndMarkExecuting` 数据库条件更新抢占待下发子任务，收尾阶段通过 `MarkTaskStatusUnlessTerminal` 终态守卫防止并发取消与正常完成互相覆盖。
3. **Redis Lua 分布式锁体系（`rcs-dispatch` + `rcs-map`）**
   - `RedisStore` 维护路段级租约锁，值内携带进程标识 `bootID` 与单调令牌序号 `tokenSeq`，续期与释放均在 Lua 脚本内完成身份校验。
   - `RedisGridStore` 维护地图网格批量占用锁，通过 Lua 脚本先全量检查冲突再统一写入。
   - `EditLockModel` 维护地图编辑会话锁，前端轮询锁状态时由后端顺带续期，保存提交前校验会话令牌。
4. **异步任务编排、非阻塞重发与故障自愈（`rcs-dispatch` + `rcs-vda`）**
   - 将单次耗时数十秒的设备机构动作放入独立 `goroutine` 异步执行，通过 `context.WithCancel` 控制超时与取消，并把每步完成进度与 DI 快照持久化到 `rcs_task.action_progress`。
   - 针对设备端旧单冲突与半途断点重规划，采用 `cancelResendState` 非阻塞状态机按调度周期采样停稳后换单重发，全局维护单调递增的 `orderUpdateId` 避免乱序拒单。
   - `classifyPauseReason` 将暂停原因划分为环境故障与配置数据故障两类，周期校验在线状态、运行模式、告警与急停复位信号，对可恢复任务自动重置重排。
5. **跨系统最终一致与高吞吐设备观测（`rcs-dispatch` + `rcs-vda`）**
   - `eventSink` 基于任务组与子任务快照幂等推导事件并写入 `rcs_fms_task_event` 台账，利用非阻塞 `channel` 即时唤醒与定时增量水位扫描，实现组内严格保序回调及 1s / 2s / 4s 指数退避重试。
   - 载具库位绑定以 RCS 为唯一权威源，放货更新本地状态后先做短间隔重试推送，失败后由防重入的异步对账协程定期扫描补偿，结合更新时间 CAS 标记同步位点。
   - `rcs-vda` 在内存与 Redis 维护多品牌车辆状态快照与告警中文映射，通过 500ms 脏标记合批发布 `rcs/vehicles` 频道，并对高频上报报文实施主题过滤、采样写入、100 MB 分片轮转与 15 GB 总量上限治理。

---

## 2. 核心功能具体实现架构图

### 2.1 Redis Lua 分布式锁体系

系统在调度资源控制（`rcs-dispatch`）与地图并发编辑（`rcs-map`）两个场景下封装了三类 Redis Lua 锁，核心原则是**校验与变更在单次 Lua 脚本中原子执行**，且**续期操作绝不重建已过期或已释放的键**。

```mermaid
flowchart LR
    subgraph DispatchLock["调度资源租约锁 (rcs-dispatch RedisStore)"]
        DKey["Key: prefix:seg:mapCode:segment"]
        DVal["Value: agv/order + 0x1f + bootID-seq + 0x1f + dir"]
        DAcq["acquireScript: 键空或同任务重连 -> SET PX"]
        DRen["renewScript: 校验前缀与令牌一致 -> PEXPIRE"]
        DRel["releaseScript: 校验前缀与令牌一致 -> DEL"]
        DKey --- DVal
        DVal --> DAcq
        DVal --> DRen
        DVal --> DRel
    end

    subgraph GridLock["批量网格原子锁 (rcs-dispatch RedisGridStore)"]
        GKey["Hash Key: prefix:grid:mapCode"]
        GField["Field: cellKey -> Value: agv/order + 0x1f + expireMs"]
        GStep1["acquireAllScript 第一阶段: 遍历全部目标格校验未过期且无他车占用"]
        GStep2["acquireAllScript 第二阶段: 全部通过后批量 HSET 写入同一过期时刻"]
        GRel["gridReleaseScript: 逐格校验 owner 匹配后 HDEL"]
        GKey --- GField
        GField --> GStep1 --> GStep2
        GField --> GRel
    end

    subgraph MapLock["地图并发编辑锁 (rcs-map EditLockModel)"]
        MKey["Key: prefix:map:edit:mapID"]
        MVal["Value: JSON token + username + name (TTL 5m)"]
        MStatus["GetMapLockStatus: 本会话轮询命中 token -> Lua 顺带续期"]
        MSave["SaveMapConfig: 校验请求 token 与当前锁 token 一致后写入 PG"]
        MRel["Release: Lua 解析 JSON 校验 token 一致 -> DEL"]
        MKey --- MVal
        MVal --> MStatus
        MVal --> MSave
        MVal --> MRel
    end
```

关键实现细节：
- **分隔符与前缀隔离**：路段锁使用不可见字符 `\x1f` 分隔 `agv/order`、令牌和方向，匹配续期与释放身份时强制包含结尾分隔符，避免短令牌前缀误匹配长令牌。
- **进程重启隔离**：`Scheduler` 启动时生成唯一 `bootID`，租约令牌由 `bootID + 任务号 + tokenSeq` 组成；新进程接管同任务时允许按 `(agv, order)` 覆盖旧令牌，旧进程残留的续期与释放请求因令牌不匹配自动失效。
- **单键哈希内嵌过期时间**：`RedisGridStore` 将同张地图的全部网格归并到单个 Hash 键内，每个 field 值中自带毫秒级过期时间戳，通过单次 Lua 脚本完成全量互斥检查与批量写入，避免部分占锁导致的状态不一致。

---

### 2.2 异步任务编排、非阻塞重发与故障自愈架构

`rcs-dispatch` 主循环（`Scheduler`）按固定周期（默认 2 秒）推进所有在途任务。耗时数十秒的设备机构动作与取消停稳等待全部从主循环剥离，确保单台设备异常不会拖慢全局调度节拍。

```mermaid
sequenceDiagram
    participant Tick as rcs-dispatch 主循环 (2s)
    participant PG as PostgreSQL (rcs_task / rcs_dispatch_run)
    participant Mech as 异步执行 goroutine (mechRun)
    participant VDA as rcs-vda (gRPC)
    participant Car as 车端设备 (MQTT)

    Tick->>PG: 1. ListDispatchable + AssignAndMarkExecuting 条件抢占
    Tick->>VDA: 2. SendOrder (全局单调递增 orderUpdateId)
    VDA->>Car: 发布 VDA5050 order 报文

    par 异步长耗时动作 (不阻塞主循环)
        Tick->>Mech: 3. startMechRun 启动 goroutine (context.WithCancel)
        Mech->>VDA: ExecuteMechanism 分步下发动作
        VDA->>Car: 执行设备动作并等待 DI 到位
        Mech->>PG: 每完成一步持久化 action_progress 与 DI 快照
        Mech-->>Tick: 加锁写入 mechRun.done / mechRun.err / vdaStatus
    and 主循环持续推进与租约续期
        Tick->>Tick: 每轮读取 mechRun 状态并持续续期 Redis 租约
    end

    alt 车端报旧单冲突或半途请求新 base
        Tick->>VDA: 4. startCancelResend 发送 cancelOrder (instantActions)
        loop 后续每轮 Tick 非阻塞推进 (cancelResendState)
            Tick->>VDA: GetVehicleState 采样位置与 driving 状态
            Tick->>Tick: 连续两轮位移小于 50mm 且 driving=false 判定停稳
        end
        Tick->>VDA: 5. 递增 orderSeq 从前向最近节点重新发单
    end

    alt 动作超时或设备报警暂停
        Tick->>PG: 6. MarkTaskStatusUnlessTerminal 写入已暂停与 pause_reason
        Tick->>Tick: 7. classifyPauseReason 归类环境故障 vs 配置故障
        Tick->>VDA: 8. 周期采样在线、模式、告警、急停复位信号
        Tick->>PG: 9. 校验全部通过时自动重置子任务为待下发并恢复任务组
    end
```

任务与任务组联动状态流转如下：

```mermaid
stateDiagram-v2
    [*] --> 待下发: rcs-orchestrator 创建任务组与子任务
    待下发 --> 执行中: AssignAndMarkExecuting 条件抢占成功
    执行中 --> 已完成: 到位且机构动作完成 (终态守卫)
    执行中 --> 已取消: 外部取消任务 (终态守卫)
    执行中 --> 已暂停: 离线 / 报警 / 动作超时 / 急停 / 数据异常

    已暂停 --> 待下发: 环境故障且安全信号全部恢复 (自动自愈)
    已暂停 --> 待下发: 人工调用 rcs-orchestrator RetryTask 重试
    已暂停 --> 已取消: 人工取消任务组

    已完成 --> [*]
    已取消 --> [*]
```

---

### 2.3 跨系统最终一致：Outbox 事件台账与载具库位对账

`rcs-dispatch` 与外部 FMS 之间维护两条强业务关联的数据同步链路：**任务状态事件回调**与**载具库位绑定投影**。两条链路均不把外部 HTTP 成功作为本地状态变更的前置条件，采用本地持久化优先加异步补偿对账的最终一致设计。

```mermaid
flowchart TB
    subgraph Trigger["状态变更触发"]
        Change["任务组 / 子任务状态变更 或 载具入库出库绑定"]
    end

    subgraph EventPath["链路 A: Outbox 事件台账与保序回调 (eventSink)"]
        Kick["非阻塞 kickCh (缓冲大小 1) 即时唤醒"]
        Ticker["定时增量水位扫描 (lastReconcileAt)"]
        Proj["projectGroupEvents 由当前状态快照幂等推导事件"]
        Ledger["PostgreSQL: rcs_fms_task_event (唯一去重键 + 组内 sequence)"]
        Drain["每组按 sequence 严格顺序取待投递行"]
        PostEvent["HTTP POST /api/v1/tasks/callbacks/events"]
        EventRetry["失败按 1s / 2s / 4s 指数退避重试 (上限 3 次)"]
    end

    subgraph CarrierPath["链路 B: 载具库位权威同步 (fms_carrier_storage)"]
        LocalAuth["PostgreSQL: rcs_carrier 写入本地权威位置"]
        FastPush["即时推送 PUT /internal/v1/runtime/carriers/code/storage (200ms / 500ms 重试)"]
        SyncLoop["独立对账 goroutine (carrierSyncRunning 防重入 + 30s 超时)"]
        ScanPending["每 2s 扫描未同步载具列表 (最多 20 条/批)"]
        MarkCAS["推送成功后按 carrier_code 与 updated_at 执行 CAS 标记 fms_synced_at"]
    end

    subgraph FMS["外部 FMS 系统"]
        FmsEvent["任务事件接收接口"]
        FmsProj["内部只读库位投影接口 (X-Fms-Service-Token)"]
    end

    Change --> Kick --> Proj
    Ticker --> Proj
    Proj --> Ledger --> Drain --> PostEvent
    PostEvent -->|"2xx 写 sent_at"| FmsEvent
    PostEvent -->|"失败更新 next_attempt_at"| EventRetry --> Drain

    Change --> LocalAuth --> FastPush
    FastPush -->|"成功"| FmsProj
    FastPush -->|"失败保留本地状态"| SyncLoop
    SyncLoop --> ScanPending --> FmsProj
    FmsProj -->|"2xx"| MarkCAS
```

关键实现细节：
- **状态快照推导事件**：状态修改分散在调度循环、编排取消与重试等多个入口，逐点埋发事件容易遗漏；`projectGroupEvents` 直接按任务组与子任务当前状态推导应当存在的完整事件序列，配合数据库唯一键 `(task_group_code, status, task_code)` 去重，天然幂等且进程重启不丢事件。
- **严格保序与防阻塞**：同一任务组内每次只投递序号最小的未发送事件，前一条未成功时不跳过发送后续事件；单次节拍通过 `maxDrainRoundsPerTick` 与 `maxEventsPerDrain` 限制处理上限，防止积压事件拖慢调度。
- **单向权威与防重入隔离**：RCS 直接控制物理搬运，作为载具位置的唯一权威源；FMS 内部投影接口只写不回调 RCS，避免双写环路。异步对账运行在独立 `goroutine` 中，由 `carrierSyncRunning` 互斥标志防止慢响应堆积多个并发对账协程，并以 30 秒 `context.WithTimeout` 隔离网络故障。

---

### 2.4 MQTT 多品牌设备接入与高频报文日志治理

`rcs-vda` 作为统一协议适配层，屏蔽仙工、海康、华睿等不同厂商的主题前缀、QoS、连接握手和告警编码差异，向上层提供统一的 gRPC 接口与状态快照。

```mermaid
flowchart LR
    subgraph Devices["多品牌车端设备"]
        CarA["仙工 / 海康 / 华睿车队"]
    end

    Broker["MQTT Broker (1883)"]

    subgraph VDA["rcs-vda 协议接入服务 (9097)"]
        Sub["Subscriber 多前缀路由解析 (5 段主题)"]
        Snap["内存快照 Subscriber.last + 60s 在线心跳窗口"]
        Alarm["按品牌查询 rcs_agv_alarm_dict 补全告警中文说明"]
        RedisState["Redis 全量快照缓存 (agvstate.Cache)"]
        Feed["500ms 脏标记合批推送 rcs/vehicles 频道"]
        RawLog["rawLogger 报文治理器"]
        Pub["Publisher 构造 order / instantActions 下发"]
    end

    subgraph Disk["本地日志存储"]
        JSONL["按 车号+日期 分片 JSONL (单文件 100 MB 轮转 / 总量上限 15 GB)"]
    end

    CarA <-->|"state QoS 0 / connection QoS 1 / order QoS 1"| Broker
    Broker --> Sub
    Sub --> Snap --> Alarm --> RedisState
    Snap --> Feed
    Sub --> RawLog --> JSONL
    Pub --> Broker
```

关键实现细节：
- **QoS 分级策略**：高频位置与状态报文 `state` 使用 `QoS 0`，偶发丢包由下一秒上报自然覆盖；在线状态 `connection`（带 retain）与下行 `order` / `instantActions` 使用 `QoS 1`，保障在线判定与指令送达。
- **客户端标识防踢下线**：未配置客户端 ID 时自动生成 `rcs-vda-<hostname>`，避免多实例同名连接被 Broker 互相顶下线。
- **高频报文磁盘保护**：车端 `state` 每秒上报一条且单条大小可达 6–200 KB（`actionStates` 持续增长），全量写入单日可达数十 GB。`rawLogger` 默认只记录 `order` 与 `instantActions`，`state` 通过 `stateEveryN` 抽样写入；单文件超过 100 MB 自动轮转为 `.1/.2`，并结合目录总占用 15 GB 上限与周期清理策略防止磁盘写满。

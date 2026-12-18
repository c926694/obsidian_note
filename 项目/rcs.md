# RCS 移动机器人调度控制系统架构与核心功能设计

## 1. 整体架构与功能描述

### 1.1 系统整体架构

RCS（Robot Control System）基于 `go-zero` 构建，实际运行由 6 个核心服务组成：统一网关 `rcs-gateway`、4 个注册到 `Nacos` 的业务与协议 gRPC 服务（`rcs-agv`、`rcs-map`、`rcs-orchestrator`、`rcs-vda`），以及事件驱动调度执行内核 `rcs-dispatch`。任务生命周期通过 `Redis Stream` 与 `gRPC` 增量状态流驱动，各服务共享 PostgreSQL 业务库与 Redis 分布式锁/缓存层，`rcs-vda` 通过 `MQTT` 接入多品牌车端设备，并与外部 FMS 完成回调和状态同步。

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

### 1.2 实际运行服务与端口划分

| 服务名称 | 源码目录 | 二进制名 | 监听端口 | 核心职责 |
|---|---|---|---|---|
| `gateway` | `gateway-api/` | `rcs-gateway` | `8110` | 唯一对外 HTTP 入口，聚合 `agvapi` / `codeapi` / `mapapi` / `orchestratorapi` / `vdaapi` 路由、Bearer Token 全局鉴权、静态文件托管、`/rcs/*` 主数据拉取与限流、`boardproxy` 调度只读代理及优雅自退重启 |
| `agv` | `rpc/agv` | `rcs-agv` | `9094` | 设备型号、车辆档案、载具类型与载具绑定管理，多品牌告警字典与状态字典维护（同时承接 `codeapi`），调用 `rcs-map` 校验地图引用并向 FMS 推送载具投影 |
| `map` | `rpc/mapx` | `rcs-map` | `9095` | 地图配置与版本快照、点位与货架库位模型、多品牌地图导入导出与激光底图管理，基于 Redis 提供地图并发编辑会话锁，与 FMS 同步站点和库位快照 |
| `orchestrator` | `rpc/orchestrator` | `rcs-orchestrator` | `9096` | 业务场景模板、第三方节点配置、机构与运动档案管理，负责任务组（`rcs_task_group`）与子任务（`rcs_task`）的创建、暂停、继续与重试，提交后向 `Redis Stream` 发布任务生命周期事件 |
| `vda` | `rpc/vda` | `rcs-vda` | `9097` | VDA5050 over MQTT 多品牌协议接入（仙工 / 海康 / 华睿），在协议层过滤冗余心跳并通过 `gRPC Server Streaming` 推送增量状态，维护告警中文映射、执行机构动作控制与高频原始报文日志治理 |
| `dispatch` | `rpc/dispatch` | `rcs-dispatch` | 无对外 gRPC 端口（本机 `127.0.0.1:19110`） | 事件驱动调度执行内核：消费 `Redis Stream` 与 `gRPC` 增量状态流，以单车 Actor 协程与集中资源仲裁推进任务，结合 Redis 租约选主、单事务收尾（`SettleTaskTx`）、乐观锁 `version`、故障自愈、Outbox 保序回调、CAS 载具对账及 `/healthz` 心跳探针 |

### 1.3 核心功能描述

1. **事件驱动任务执行引擎与高可用（`common/taskevent` + `common/vdastream` + `rcs-dispatch`）**
   - `rcs-orchestrator` 在建组、继续、重试、取消提交后向 `Redis Stream`（`<prefix>:stream:task_events`）写入事件，`rcs-dispatch` 通过 Consumer Group 阻塞读取（`XREADGROUP BLOCK`）、手动确认（`XACK`）及超时未确认认领（`XAUTOCLAIM`）实时响应。
   - `rcs-vda` 通过 `SubscribeDelta` 过滤纯心跳上报，仅在节点序号、行驶态、报警、动作状态或位移达到阈值（50mm）时经 `vdastream` 原生 Protobuf gRPC 流推送给 `rcs-dispatch`。
   - `rcs-dispatch` 采用单车状态机 `goroutine`（`ActorHub`）顺序消费单车事件，由 `TrafficCoordinator` 集中处理跨车锁仲裁，由 `ExecutorRegistry` 适配多通道执行器；入口通过 `leader.Elector` 的 Redis 租约实现主备选主与崩溃重建，并暴露 `/healthz` 心跳探针。
2. **PostgreSQL 单事务收尾与乐观锁（`rcs-dispatch`）**
   - `rcs_task` 与 `rcs_task_group` 维护 `version` 乐观锁版本号，每次状态跃迁递增 `version`。
   - `SettleTaskTx` 在同一 PostgreSQL 事务内原子提交 `rcs_dispatch_run` 终态、`rcs_task` 终态守卫更新、暂停原因与排队名额释放、`rcs_task_group` 状态推进与终态车辆解锁以及事务性 Outbox 事件写入；提交后若任务组仍有下一段待执行，通过 `Kick()` 立即唤醒推进。
3. **Redis Lua 分布式锁体系（`rcs-dispatch` + `rcs-map`）**
   - `RedisStore` 维护路段级租约锁，值内携带进程标识 `bootID` 与单调令牌序号 `tokenSeq`，续期与释放均在 Lua 脚本内完成身份校验。
   - `RedisGridStore` 维护地图网格批量占用锁，通过 Lua 脚本先全量检查冲突再统一写入。
   - `EditLockModel` 维护地图编辑会话锁，前端轮询锁状态时由后端顺带续期，保存提交前校验会话令牌。
4. **长耗时异步动作编排与异常分级自愈（`rcs-dispatch` + `rcs-vda`）**
   - 耗时数十秒的设备机构动作由独立 `goroutine`（`mechRun`）配合 `context.WithCancel` 异步执行，完成时立即触发 `Kick()` 唤醒，并持久化每步进度与 DI 快照。
   - 维护全局单调递增的 `orderUpdateId` 与非阻塞停稳重发状态机（`cancelResendState`）；异常按环境故障与配置数据故障分级，周期校验安全信号对可恢复任务自动重置重排。
5. **事务性 Outbox 台账、CAS 载具对账与高频日志治理**
   - `eventSink` 基于唯一去重键台账实现向 FMS 的组内严格保序回调与 1s / 2s / 4s 指数退避重试。
   - 载具库位同步复用连接池 HTTP 客户端，异步对账回写同步位点时通过 `MarkCarrierFMSSyncedCAS` 校验 `bound_at` 防止并发新变更被覆盖。
   - `rawLogger` 针对高频车端报文执行按主题过滤、抽样写入、100 MB 分片轮转与 15 GB 总量上限控制。

---

## 2. 核心功能具体实现架构图

### 2.1 事件驱动任务执行引擎与主备高可用

主链路取消定时扫表依赖，由 `Redis Stream` 任务事件、`gRPC` 车端增量状态流与段间 `Kick()` 内部事件共同驱动；低频看门狗定时器仅处理超时回收与状态巡检。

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

---

### 2.2 Redis Lua 分布式锁体系

系统在调度资源控制（`rcs-dispatch`）与地图并发编辑（`rcs-map`）场景下封装了三类 Redis Lua 锁，核心原则是**校验与变更在单次 Lua 脚本中原子执行**，且**续期操作绝不重建已过期或已释放的键**。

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

---

### 2.4 跨系统最终一致与 MQTT 高频日志治理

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

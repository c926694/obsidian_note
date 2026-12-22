# 基础认知

## 核心架构

| 组件 | 一句话核心作用 |
|------|---------------|
| **Producer** | 生产者，将消息**发布**到指定 Topic，控制分区策略、确认机制（acks） |
| **Broker** | 消息代理节点，Kafka 集群的**服务器实例**，负责消息存储、收发、副本管理 |
| **Consumer** | 消费者，从 Topic **拉取（pull）** 消息，通过 Consumer Group 实现负载均衡 |
| **Topic** | 逻辑上的消息**类别/频道**，消息按 Topic 组织 |
| **Partition** | Topic 的**物理分片**，并行度和有序性的最小单元 |
| **ZooKeeper / KRaft** | 元数据**协调者**，负责选主（Controller）、集群成员管理（新版 KRaft 逐步替代 ZK） |
| **Controller** | 集群**大脑**，负责 Partition Leader 选举、副本状态机管理（由某个 Broker 兼任） |
| **Consumer Group** | 消费组，实现**点对点**（组内单消费）与**发布订阅**（组间多消费）两种模型 |

**Producer** — 发送确认：`acks=0`（不确认）、`acks=1`（Leader 确认）、`acks=all`（ISR 全部确认）；分区策略：轮询、key 哈希、自定义；幂等与事务：`enable.idempotence=true` + `transactional.id` 实现精确一次语义（EOS）

**Broker** — 有状态存储节点（本地磁盘持久化 Partition 日志段与副本状态；不维护消费者内存态进度，由 Consumer 将 offset 提交至内部 Topic `__consumer_offsets`）；高性能得益于顺序写磁盘 + Page Cache + 零拷贝（`sendfile`）+ 批量压缩；每个 Broker 可承载数千个 Partition

**Consumer & Consumer Group** — Pull 模型主动拉取，无背压问题；Rebalance 在组成员/分区变更时触发，`static group membership` 可缓解重平衡风暴；Offset 提交分自动（可能重复消费）与手动（精确控制）

**Partition & 副本机制** — Leader-Follower 模型：1 个 Leader（读写）+ N 个 Follower（同步备份）；ISR（In-Sync Replicas）是一致性核心；AR（Assigned Replicas）为全部分配副本；OSR（Out-of-Sync Replicas）为落后副本

**Controller** — Leader 选举（从 ISR 中选最合适的 Follower）；Partition 分配与迁移；Topic 创建/删除/修改

## Topic → Partition → Replica 关系

层层向下：一个 **Topic** 切分为多个 **Partition** 实现并行，每个 **Partition** 有多个 **Replica** 实现高可用。

| 层级 | 作用 |
|------|------|
| **Topic** | **逻辑隔离**，消息的分类容器，生产者写 Topic、消费者读 Topic，解耦双方 |
| **Partition** | **物理分片 + 并行单元**，消息水平切分，Partition 内有序；Partition 数 = 最大并发度 |
| **Replica** | **冗余容错**，Leader 负责读写，Follower 同步备份；Broker 宕机时从 ISR 中晋升新 Leader |

**Offset（偏移量）** — Partition 内每条消息的**逻辑序号**，不是文件物理位置。
- 消息追加时由 Leader Broker 按顺序递增分配（从 0 开始）
- Consumer 用 offset 标记消费进度：消费到 offset=X → 下一条拉 offset=X+1
- 可以**主动 seek 到任意 offset** 重新消费（回退、回溯）
- Offset 只在所属 Partition 内有效，不同 Partition 间独立计数

## 高吞吐核心机制

Kafka 的高吞吐源于对**写入链路**与**读取链路**上每一类硬件与系统开销的针对性消除：

### 写入链路优化
1. **批量聚合与压缩（减少网络往返）**：Producer 在内存 `RecordAccumulator` 中按 Partition 将多条消息攒成批次（受 `batch.size` 与 `linger.ms` 控制），在批次级别统一压缩后一次网络请求发送，分摊网络协议头与压缩字典开销。
2. **日志末尾顺序追加 + Page Cache（消除随机磁盘写）**：每个 Partition 对应磁盘上的分段日志文件，新消息只向文件末尾顺序追加，不做原地修改。写入直接进入操作系统 Page Cache 并由内核后台异步刷盘，把磁盘随机寻道转化为高速顺序写（单盘顺序写可达数百 MB/s，远高于百 KB/s 级的随机写）。
3. **多 Partition 水平并行（消除单点锁与单机上限）**：一个 Topic 划分为多个 Partition 分散在不同 Broker 上。每个 Partition 拥有独立的日志目录与顺序写通道，彼此无锁竞争；Producer 可并行写入多个 Partition，Consumer Group 内最多支持与 Partition 数量相等的 Consumer 并行消费。

### 读取链路优化
1. **稀疏索引二分定位**：Consumer 携带目标 `offset` 批量拉取（受 `fetch.min.bytes`、`fetch.max.wait.ms` 控制），Broker 在 `.index` 稀疏索引文件中通过二分查找快速定位物理文件位置，再顺序读取 `.log` 数据段。
2. **零拷贝 `sendfile`（消除用户态与内核态冗余拷贝）**：Broker 转发消息时无需在应用层修改内容，传统 `read` + `write` 需要经过 4 次数据拷贝和 4 次上下文切换（磁盘 → Page Cache → 用户态缓冲区 → Socket Buffer → 网卡）。调用 `sendfile` 配合网卡 Scatter-Gather DMA 后，流程缩减为：
   1. `sendfile` 触发一次用户态到内核态切换，DMA 将数据从磁盘读入 Page Cache（若数据仍在 Page Cache 中则直接命中）。
   2. 内核仅将数据在 Page Cache 中的内存地址与长度描述符写入 Socket Buffer，**无 CPU 数据拷贝**。
   3. 网卡 DMA 引擎依据描述符直接从 Page Cache 聚合数据发送至网络。
   4. `sendfile` 返回（一次内核态到用户态切换）。

   全程省去 2 次全量 CPU 数据拷贝与 2 次上下文切换。

## 推拉模型

Kafka 采用“**Producer 推送、Consumer 拉取**”的混合模式：

- **Producer → Broker（Push）**：生产端产生数据后攒批推送给 Broker，由 `acks` 机制控制写入确认级别。
- **Broker → Consumer（Pull）**：消费端按自身处理节奏主动向 Broker 发起 `FetchRequest` 拉取数据。

**为什么 Broker 不采用主动推送给 Consumer？**
1. **消费速率解耦与天然背压**：不同消费组处理耗时差异极大，由 Broker 推送必须实时感知每个 Consumer 的负载并在下游变慢时做流控缓冲，服务端状态复杂度剧增；由 Consumer 主动拉取时，处理完当前批次再拉下一批，不会压垮消费端。
2. **便于批量拉取与回溯消费**：Consumer 可按需指定单次拉取字节数与任意历史 `offset` 重新消费。
3. **长轮询消除空转**：当 Partition 暂时没有新消息时，Broker 不会立即返回空包，而是将 `FetchRequest` 挂起直到数据量达到 `fetch.min.bytes` 或等待超时 `fetch.max.wait.ms` 再返回，兼顾低延迟与低无效请求率。

## 生产者与消费者执行链路

### Producer 发送链路

```mermaid
flowchart LR
    A["业务线程 producer.send()"] --> B["1. 序列化 key 与 value"]
    B --> C["2. 分区器定位目标 Partition"]
    C --> D["3. 写入 RecordAccumulator 对应批次"]
    D -->|满 batch.size 或到 linger.ms| E["4. 后台 Sender 线程按 Broker 打包发送"]
    E --> F["5. Broker Leader 顺序追加并按 acks 确认"]
    F --> G["6. 回调通知 Future / Callback"]
```

- **分区路由**：指定 key 时默认按哈希取模固定路由到同一 Partition；未指定 key 时使用 Sticky Partitioner（粘性分区），先攒满一个批次发往同一分区再切换下一个分区，减少零碎小批次。
- **内存缓冲解耦**：业务线程只负责序列化并将消息写入 `RecordAccumulator` 即可返回，真正的网络收发由后台单个 `Sender` 线程按目标 Broker 合并发送。

### Consumer 消费链路

```mermaid
flowchart LR
    A["1. 加入 Consumer Group 并获分配 Partition"] --> B["2. 携带 offset 发送 FetchRequest"]
    B --> C["3. Broker 二分查索引并用 sendfile 零拷贝返回"]
    C --> D["4. Consumer 反序列化并执行业务逻辑"]
    D --> E["5. 提交新 offset 到 __consumer_offsets"]
    E --> B
```

- **offset 提交策略**：自动提交（`enable.auto.commit=true`，默认每 5 秒提交一次）可能在业务未处理完就提前提交（引发丢消息）或处理完未到 5 秒进程崩溃（引发重复消费）；对可靠性有要求时应关闭自动提交，在业务持久化成功后手动调用 `commitSync` / `commitAsync`。

## 重平衡（Rebalance）

Consumer Group 中 **Partition 所有权重新分配**的过程，本质是消费组的"成员变更选举"。

**何时触发**：
- Consumer **加入**组（新实例启动）
- Consumer **离开**组（关闭/崩溃）
- Consumer **超时**（`session.timeout.ms` 内没发心跳，被判定宕机）
- **Partition 数变更**（Topic 扩容）

**流程（Classic 消费组协议：`JoinGroup` + `SyncGroup`）**：

```mermaid
sequenceDiagram
    participant C as Consumer 成员
    participant GC as Group Coordinator（Broker）
    participant GL as Group Leader（某个 Consumer）
    C->>GC: 1. 发送 JoinGroup（上报订阅信息与分配策略）
    GC->>GL: 2. 选出 Group Leader，下发全组成员列表
    GC-->>C: 返回成员确认（不含分配方案）
    GL->>GL: 3. Group Leader 在客户端本地计算 Partition 分配方案
    GL->>GC: 4. 发送 SyncGroup（携带完整分配方案）
    C->>GC: 4. 发送 SyncGroup（载荷为空，等待分配结果）
    GC-->>C: 5. SyncGroup 响应下发各自负责的 Partition
    GC-->>GL: 5. SyncGroup 响应确认生效
```

**关键分工**：Broker 端的 Group Coordinator 负责成员管理与协调转发，**具体的 Partition 分配方案由被选为 Group Leader 的 Consumer 在客户端计算**。

**Eager Rebalance 的问题**：
- **全局暂停消费（Stop The World）**：旧版 Eager 协议在重平衡开始前会收回全部 Consumer 手中的 Partition，导致整个消费组停顿。
- **重复消费**：Partition 切换归属后，新 Consumer 从上一次已提交的 offset 开始消费，未及时提交的消息会被重复处理。

**优化方案**：

1. **Static Group Membership**（配置固定的 `group.instance.id`）
   - Consumer 在会话超时窗口内短暂重启时仍保留原成员身份，不触发 Rebalance。
2. **Cooperative Rebalance**（`CooperativeStickyAssignor` 增量协作式重平衡）
   - 分多轮逐步迁移少量受影响的 Partition，每轮只暂停需要转移的分区，其余分区照常消费，消除全组停顿。

## Kafka vs RabbitMQ vs RocketMQ

|          | **Kafka**         | **RabbitMQ**                           | **RocketMQ**      |
| -------- | ----------------- | -------------------------------------- | ----------------- |
| **模型**   | Topic + Partition | Exchange + Queue                       | Topic + Queue（分区） |
| **消费模型** | Consumer **拉取**   | **推+拉**都有（默认推送）                        | Consumer **拉取**   |
| **吞吐**   | **极高**（百万/秒）      | **低**（万/秒）                             | **高**（十万/秒）       |
| **延迟**   | 毫秒级               | **微秒级**                                | 毫秒级               |
| **顺序性**  | Partition 内有序     | 单队列有序                                  | 队列内有序             |
| **消息删除** | 按时间/大小**自动清理**    | **消费后删除**                              | 按时间清理，可回溯         |
| **事务**   | 支持（0.11+）         | 较弱                                     | **事务消息强**         |
| **路由**   | 无，靠分区             | **Exchange 灵活路由**（direct/topic/fanout） | 简单                |
| **适用**   | 日志、流处理、大数据        | 企业内部、复杂路由、低延迟                          | 电商交易、金融、事务        |

**一句话记**：
- **Kafka** — 为**吞吐**而生，日志/流处理王者，牺牲复杂路由
- **RabbitMQ** — 为**灵活路由 + 低延迟**而生，业务系统之间消息传递
- **RocketMQ** — **介于两者之间**，阿里为电商场景优化，事务消息最强

**选型**：大数据/日志选 Kafka，业务解耦/复杂路由选 RabbitMQ，电商交易/要事务选 RocketMQ。


# 消息

## 消息丢失与重复消费（为什么必须成对设计）

消息从生产到消费跨越 Producer、Broker、Consumer 三个独立节点，无法通过单次操作实现分布式原子性，因此工程上通常采用“**全链路零丢失（至少一次投递）+ 消费端幂等去重**”组合方案。

### 防止消息丢失（四道联动防线，缺一不可）

1. **生产端配置 `acks=all` + 无限重试 + 幂等（`enable.idempotence=true`）**：确保只有 ISR 中全部同步副本写入成功才返回确认；仅设 `acks=1` 时，若 Leader 写完即宕机且 Follower 尚未同步，消息就会丢失。发送回调里需对最终超时失败的消息持久化告警并补发。
2. **Broker 端配置 `replication.factor >= 3` + `min.insync.replicas >= 2`**：`acks=all` 单独配置不够，若 ISR 缩容到仅剩 Leader 一个副本，`acks=all` 实际退化为 `acks=1`。设置 `min.insync.replicas=2` 强制要求至少两个副本写入成功才算成功，用多副本内存容错弥补 Page Cache 尚未刷盘的断电风险。
3. **禁止非同步副本参与选主（`unclean.leader.election.enable=false`）**：当 ISR 全部宕机时宁可短暂不可写，也不选举数据落后的 OSR 副本为新 Leader，防止已提交消息丢失。
4. **消费端关闭自动提交，业务处理完成后手动提交 `offset`**：自动提交可能在业务执行前就推进了 `offset`，一旦消费进程崩溃就会漏消费；同时业务代码不能吞掉异常而照常提交 `offset`。

### 为什么重复消费必然存在以及如何应对

**根本原因**：只要遵循“先处理业务、后提交 offset”来防止丢消息，就必然存在“业务已经成功提交数据库，但在提交 offset 到 Broker 前进程崩溃、网络超时或触发 Rebalance”的窗口期。重启或换新 Consumer 后会从旧的已提交 offset 重新拉取，导致同一条消息被再次投递。

常见触发场景包括：处理完成提交 offset 前进程崩溃、处理耗时超过 `max.poll.interval.ms` 被踢出消费组触发 Rebalance、自动提交周期内重启。

**两类解决手段**：
- **业务层幂等消费（通用方案）**：每条消息携带全局唯一业务事件 ID（如 `order_id` 或 `event_id`），在消费端借助数据库唯一索引、消费记录表（Inbox）或带状态条件的状态机更新，保证同一事件处理多次与处理一次的业务结果完全相同。
- **Kafka 事务 + 精确一次语义（EOS）**：适用于 **`Consume → Transform → Produce`**（读取上游 Topic、处理后写入下游 Topic）的 Kafka 内部闭环。由事务型 Producer 通过 `sendOffsetsToTransaction()` 将下游消息写入与上游 Consumer 的 `__consumer_offsets` 提交绑定在同一事务内，下游消费者配置 `isolation.level=read_committed`。如果业务需要写外部数据库（如 MySQL），Kafka 事务无法覆盖数据库，仍需依赖业务幂等。

## 顺序性保证

**Kafka 只保证 Partition 内有序，不保证 Partition 间有序。** 这是吞吐和顺序的取舍。

**分区内有序如何实现**：

| 环节 | 保证机制 |
|------|----------|
| **Producer** | 相同 key 进同一 Partition（`hash(key) % 分区数`） |
| **Broker** | 消息追加到日志末尾，严格按 offset 递增 |
| **Consumer** | 每个 Partition 单线程消费，按 offset 顺序拉 |

**全局有序 vs 分区内有序**：

| | 分区内有序 | 全局有序 |
|--|-----------|---------|
| 怎么做 | 同 key 进同 Partition，单线程消费 | 整个 Topic 只有 **1 个 Partition** |
| 吞吐 | **高**，N 个 Partition 并行 | **极低**，单 Partition + 单 Consumer |
| 适用 | 绝大多数业务（按订单/用户路由） | 极少数全局严格有序（如 binlog） |

**常见坑**：
- Producer 开启幂等（`enable.idempotence=true`）后，Broker 通过 Producer ID 与序列号保证单连接并发请求（`max.in.flight.requests.per.connection <= 5`）在重试时仍严格有序。
- Consumer 多线程并发处理同一 Partition 的消息会导致处理完成顺序错乱，保序消费需在同一 Partition 维度串行处理（或按业务键哈希分发到固定工作协程）。
- Rebalance 切换期间，未及时提交 offset 可能导致重复投递或短暂乱序。

**为什么多分区无法全局有序**：  
消息进入不同 Partition 后，各自拥有独立的网络批次、重传时机与独立日志文件，Consumer 并发从多个 Partition 拉取时，无法得知不同分区之间两条消息的全局先后顺序。多分区提升并行吞吐的代价正是放弃跨分区全局顺序；需要全局严格顺序时，只能把 Topic 设为 1 个 Partition（或将所有消息路由到同一个 key），代价是退化为单通道串行处理。

## 消息乱序原因与避免

除了跨多 Partition 导致的天然无序，**即使在同一 Partition 内也可能出现乱序**。

**常见原因**：

| 原因                 | 说明                                                    | 发生在哪端    |
| ------------------ | ----------------------------------------------------- | -------- |
| **Producer 重试**    | `max.in.flight.requests=5`，请求 A 失败重试，B 先到 Broker，A 后到 | Producer |
| **多线程共享 Producer** | 多个线程同时 `send()`，发送先后和实际到达 Broker 的顺序不一致               | Producer |
| **Consumer 多线程处理** | 同一 Partition 的消息被多个线程并行处理，处理完成顺序不可控                   | Consumer |


**如何避免**：

| 场景                   | 解决方案                                                                                          |
| -------------------- | --------------------------------------------------------------------------------------------- |
| **Producer 重试乱序**    | 开启幂等（`enable.idempotence=true`），Broker 基于序列号机制保证并发在途请求（`<= 5`）重试不乱序 |
| **多线程发乱序**           | 保证同 key 进入同一 Partition；同一 key 的消息由生产端串行发送或等待前一条同步发送（`send().get()`）确认后再发下一条 |
| **Consumer 多线程处理乱序** | 同一 Partition 的消息保持单线程/单协程串行处理，或按业务 key 哈希路由到固定顺序队列 |

# 消息堆积

## 积压原因

**消费端**（最常见）
- 消费速度 < 生产速度（处理逻辑慢：调外部 API、DB 慢、重业务）
- Consumer 数 < Partition 数（有 Partition 没人消费）
- Consumer 挂掉/心跳超时被踢出组
- Rebalance 频繁（Stop The World 停止消费）

**生产端**
- 瞬时流量突增（大促/秒杀），消费跟不上
- 生产重试过多 + `acks=all`，写入变慢

**Broker 端**
- 磁盘 IO 瓶颈、网络带宽打满
- 热点 Partition（数据分布不均，单分区堆积）
- 机器资源不足、副本同步慢拖慢写入

## 排查步骤

1. **查看积压分布**：执行 `kafka-consumer-groups --describe --group <group>`，检查每个 Partition 的 `LAG`（积压量），判断是全部分区均匀上涨还是个别热点分区剧增。
2. **对比生产与消费速率**：若生产速率持续高于消费速率，说明消费处理能力不足；若生产平稳但部分分区 `LAG` 持续增长，说明存在无人消费的分区或异常卡顿实例。
3. **检查 Consumer 实例状态**：核对存活 Consumer 数量是否小于 Partition 数；查看日志是否存在心跳超时、频繁 Rebalance、下游接口超时、数据库锁等待或 OOM 报错。
4. **检查 Broker 资源与副本**：核对 Broker 磁盘 IO、网络带宽、CPU 与 ISR 副本同步状态，排除服务端写入和拉取瓶颈。

## 解决方案（按根因对应）

| 场景 | 处理方式 |
| --- | --- |
| Consumer 数小于 Partition 数且下游有余量 | 增加 Consumer 实例直到等于 Partition 数 |
| 单条消费逻辑耗时高（外部 RPC / 慢 SQL） | 优化业务逻辑：批量写入、引入缓存、异步化，避免盲目加实例把下游打垮 |
| 瞬时流量峰值导致严重积压 | 临时扩容并采用旁路转发：新建更多 Partition 的临时 Topic，用高速转发消费组将积压消息快速迁入临时 Topic，再启动多倍消费者并行消化 |
| 单个热点 Partition 积压 | 重新设计分区 key 粒度（例如增加随机后缀或更小粒度的业务维度），使消息均匀分布 |
| Broker 磁盘或网络打满 | 扩容 Broker 节点并执行分区重分配，均衡各节点负载 |

## 增加消费者一定能解决积压吗？

取决于当前 Consumer 数量与 Partition 数量的关系，以及瓶颈是否在消费端：

- **并行度上限由 Partition 数决定**：在同一个 Consumer Group 内，为了保证 Partition 内消息按序消费，**同一个 Partition 在同一时刻最多只能分配给 1 个 Consumer**。当 Consumer 数量已经等于 Partition 数量时，再增加新 Consumer 只会闲置，必须先扩容 Partition 再增加 Consumer。
- **下游瓶颈时加消费者适得其反**：如果积压根因是数据库慢查询或第三方接口限流，增加消费者只会放大下游并发压力，导致超时和重试雪崩，必须先优化下游耗时或限流消费。


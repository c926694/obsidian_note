# 基础认知

## 核心架构

| 组件                 | 核心作用                                                     |
| ------------------ | -------------------------------------------------------- |
| **Producer**       | 查询 Topic 路由，选择 MessageQueue 发送消息，处理发送结果和重试               |
| **NameServer**     | 接收 Broker 路由注册，为客户端提供 Topic、队列与 Broker 地址信息              |
| **Broker**         | 接收、存储和投递消息，处理消费进度、消费确认和重试                                |
| **Consumer**       | 获取消息、执行业务逻辑并反馈处理结果                                       |
| **Consumer Group** | 定义一套 业务消费进度。订单、库存和通知服务可以为同一个 Topic 各建一个组                 |
| **Proxy**          | 为 5.x gRPC SDK 提供接入层。可与 Broker 同进程部署，也可独立部署              |
| **Controller**     | 在 Controller 模式下管理 Broker 副本状态和主节点选举，可独立部署或嵌入 NameServer |

**客户端怎么找到 Broker？** 以传统 Remoting 客户端为例，Broker 向配置的 NameServer 注册路由，客户端查询路由并缓存，然后直接访问 Broker。普通消息的收发经过 Broker。使用 5.x gRPC SDK 时，客户端连接 Proxy。

**主 Broker 故障后一定能自动切换吗？** 要看部署模式。传统固定主从部署中，配置从节点只表示具备复制能力。采用 5.x Controller 模式时，Controller 可以按副本状态选举新主节点。部署时还要分别考虑主节点切换能力、副本确认条件和刷盘方式。

[RocketMQ 部署方式](https://rocketmq.apache.org/docs/deploymentOperations/01deploy/) · [RocketMQ 自动切换部署](https://rocketmq.apache.org/docs/deploymentOperations/03autofailover/)

### Topic、MessageQueue 和 Broker 存储

**先确定 `MessageQueue`，再查对应的 `ConsumeQueue`**。

1. **写入时**，同一个 Broker 上各个 Topic 的队列共享一份 `CommitLog`，里面保存的是完整的消息记录。
2. **读取时**，消费者指定 `MessageQueue` 和要读的 `Queue Offset`。Broker 在对应的 `ConsumeQueue` 中按这个编号查索引，得到 `CommitLog Offset`。
3. **消费时**，Broker 按这个物理偏移量从 `CommitLog` 读取消息正文，返回给消费者处理。

| 概念                   | 作用                                      |
| -------------------- | --------------------------------------- |
| **Topic**            | 消息的逻辑分类，例如 `order-events`               |
| **MessageQueue**     | 客户端用于路由和消费分配的逻辑队列，由 `topic`、`brokerName` 和 `queueId` 标识 |
| **ConsumeQueue**     | Broker 为对应逻辑队列维护的消费索引。索引项保存消息在 CommitLog 中的物理位置和消息大小等信息 |
| **CommitLog**        | Broker 保存完整消息的物理日志。同一个 Broker 上的多个逻辑队列可以共用这份日志 |
| **IndexFile**        | Broker 按 Topic 和消息 Key 查询消息时使用的索引 |
| **Queue Offset**     | 消息在所属逻辑队列里的位置，每个队列独立编号                  |
| **CommitLog Offset** | 消息在 Broker 物理日志中的位置，存储层可以用它定位消息正文       |
| **Consumer Offset**  | 队列级消费时，消费组在对应队列上的进度。不同消费组可以独立推进         |
| **Tag / Key**        | Tag 用于订阅过滤，Key 用于按业务标识查询消息。业务幂等需要在消费端实现 |

**MessageQueue 和 ConsumeQueue 怎么配合？** Producer 根据 `MessageQueue` 选择发送目标。Broker 将消息追加到 CommitLog，再为对应的 ConsumeQueue 建立索引。以队列级拉取为例，Broker 收到目标队列和 Queue Offset 后，先查对应的 ConsumeQueue，取得 CommitLog Offset，再读取消息正文并返回给 Consumer。

例如，订单创建消息写入 `order-events`。库存组和通知组各自订阅，同一条消息可以分别触发库存处理和通知处理。消费成功后，消息正文仍按 Broker 的保留策略存储，可以在保留范围内回溯。磁盘空间不足时，历史文件可能提前清理。

[MessageQueue 源码](https://github.com/apache/rocketmq/blob/rocketmq-all-5.3.4/common/src/main/java/org/apache/rocketmq/common/message/MessageQueue.java) · [消费进度](https://rocketmq.apache.org/docs/featureBehavior/09consumerprogress/) · [消息存储与清理](https://rocketmq.apache.org/docs/featureBehavior/11messagestorepolicy/)

## 高吞吐核心机制

| 机制                    | 怎么工作                                               |
| --------------------- | -------------------------------------------------- |
| **CommitLog 顺序追加**    | 经典文件存储中，同一 Broker 上多个 Topic 的消息正文追加到共享的物理日志，减少随机写  |
| **ConsumeQueue 逻辑索引** | 按 Topic 和队列保存消息定位信息。消费者按队列位置获取对应的物理位置，再读 CommitLog |
| **IndexFile 查询索引**    | 按消息 Key 等信息检索消息，适用于排查指定业务事件                        |
| **文件映射与页缓存**          | 热数据可以从操作系统页缓存读取。冷数据读取、刷盘和复制仍可能限制吞吐                 |
| **并行处理**              | 多个 Broker 分担存储请求，多个队列或消息并行交付。具体并行方式取决于客户端与消息类型     |

**为什么 CommitLog 和 ConsumeQueue 分开？** Broker 可以把多个队列的正文集中顺序写入，同时让消费者按自己的队列定位消息。消费链路先确定逻辑队列和位置，再读消息正文。

## 推拉模型

| 类型 | 消费端怎么使用 | 典型场景 |
|------|----------------|----------|
| **传统 `DefaultMQPushConsumer`** | 默认按队列分配，SDK 内部拉取并分发给监听器，通过回调返回结果 | 传统 Remoting 应用 |
| **5.x gRPC `PushConsumer`** | SDK 在后台长轮询并维护本地缓冲，调用监听器处理消息 | 应用只需实现消费回调 |
| **5.x `SimpleConsumer`** | 应用调用 `receive` 获取消息，业务成功后调用 `ack`，自行管理处理并发 | 应用需要控制拉取批次、并发和不可见时长 |
| **队列级 Pull Consumer** | 应用管理队列拉取和消费进度 | 需要按队列控制进度的场景 |

**PushConsumer 的 Push 在哪一层？** 业务代码看到的是 SDK 主动调用监听器。网络侧由 SDK 发起拉取请求，Broker 在长轮询中等待新消息或请求超时。

**SimpleConsumer 的不可见时长有什么用？** 消息交付后会暂时对组内其他消费者不可见。确认成功后结束本次投递，确认超时后消息可能再次交付。处理耗时超过不可见时长时，两个实例可能先后拿到同一条消息，甚至同时执行业务。

[消费者类型](https://rocketmq.apache.org/docs/featureBehavior/06consumertype/) · [消费重试](https://rocketmq.apache.org/docs/featureBehavior/10consumerretrypolicy/)

## 生产者消费者流程

**Producer 发送流程**（传统 Remoting 客户端）

```mermaid
sequenceDiagram
    participant P as Producer
    participant N as NameServer
    participant B as Broker
    P->>N: 缓存缺少路由时查询 Topic
    N-->>P: 返回 Broker 和队列路由
    P->>B: 选择队列并发送消息
    B->>B: 追加 CommitLog，按配置处理刷盘与副本确认
    B-->>P: 返回发送结果
```

**Consumer 消费流程**

1. 消费者以指定的 Consumer Group 订阅 Topic。组内实例使用一致的订阅条件。
2. 队列级客户端按分配到的队列和消费进度获取消息。5.x gRPC 客户端通过 Proxy 请求消息，由 Broker 处理交付和逐条确认。
3. 消费者执行业务操作，并等待业务事务提交。
4. 队列级客户端按 SDK 语义反馈结果并维护进度。5.x PushConsumer 返回成功，SimpleConsumer 显式调用 `ack`。
5. 失败时进入相应的重试流程。可回溯范围随消息保留情况变化。

## 消费负载均衡与队列重分配

**传统客户端怎么重分配队列？** 以集群消费、默认启用客户端重分配的 `DefaultMQPushConsumer` 为例，客户端取得 Topic 的队列列表和 Broker 提供的同组消费者 ID 列表，对两份列表排序，再调用 `AllocateMessageQueueStrategy` 算出自己负责的队列。组成员或队列列表变化后，客户端按新结果增减本地消费队列。这一流程在源码中的入口是 `RebalanceImpl.doRebalance`。

**队列级重分配对消费有什么影响？** 分配稳定后，同组每个队列由一个实例负责。变化期间，各实例获知新成员列表的时间可能不同，新实例也可能从已保存的进度重新处理一部分消息，因此业务需要幂等。

**5.x gRPC 客户端怎么分配？** `PushConsumer` 和 `SimpleConsumer` 使用消息级负载均衡。多个同组实例可以通过 Proxy 请求同一队列里的普通消息，Broker 在交付后按消息设置不可见时长，并处理逐条确认。实例退出时，未确认的消息可依照重试策略再次交付。同一个 FIFO Message Group 仍需按顺序处理。

[RocketMQ 5.3.4 队列重分配源码](https://github.com/apache/rocketmq/blob/rocketmq-all-5.3.4/client/src/main/java/org/apache/rocketmq/client/impl/consumer/RebalanceImpl.java#L207) · [消费者负载均衡](https://rocketmq.apache.org/docs/featureBehavior/08consumerloadbalance/) · [消费重试](https://rocketmq.apache.org/docs/featureBehavior/10consumerretrypolicy/)

## Kafka vs RabbitMQ vs RocketMQ

| 维度 | Kafka | RabbitMQ | RocketMQ |
|------|-------|----------|----------|
| **组织方式** | Topic + Partition | Exchange 按绑定规则路由到 Queue | Topic + MessageQueue |
| **消费进度** | 消费组按分区记录 offset | 常见工作队列在成功确认后移除消息 | 按客户端类型管理队列进度或逐条确认 |
| **顺序范围** | 分区顺序，业务处理需配合保序 | 队列顺序受多个消费者、重新入队等因素影响 | 5.x FIFO 按 Message Group 保序，传统模式按业务键选择队列并顺序消费 |
| **特点** | 可回溯的事件日志与流处理生态 | 灵活的 Exchange 路由和工作队列 | FIFO、延迟和事务消息 |
| **典型用途** | 日志、CDC、流式计算 | 任务队列、灵活路由 | 订单、支付、通知等业务事件 |

# 消息

## 消息丢失场景

| 阶段 | 常见场景 | 处理方式 |
|------|----------|----------|
| **生产端** | 业务事务提交后，发送还未完成，进程异常退出 | 使用事务消息或 Transactional Outbox 保存待投递事件。重试时沿用同一个业务事件 ID |
| **发送确认** | 请求超时，Producer 未收到发送结果 | 按发送结果未知处理。Broker 可能已经收到消息，重试时消费端要能识别重复事件 |
| **Broker 存储** | 消息已写入缓存，尚未刷盘或复制时发生故障 | 按业务要求选择刷盘和副本确认策略。同步刷盘和同步复制解决不同风险 |
| **消费端** | 提前确认，随后业务操作失败 | 业务提交后再确认。记录重试耗尽的消息并安排补偿 |
| **消息保留** | 积压时间超过保留窗口，旧消息被清理 | 同时监控最老消息等待时间和磁盘余量，给故障恢复留出时间 |

**`SEND_OK` 表示什么？** 传统客户端收到 `SEND_OK`，表示 Broker 按当前配置完成了成功确认。同步刷盘用 `SYNC_FLUSH`，传统同步主从模式用 `SYNC_MASTER`。在 Controller 模式下，要看 `inSyncReplicas`、`minInSyncReplicas` 或 `allAckInSyncStateSet` 等配置。刷盘确认和副本确认分别回答本机是否写入磁盘、消息是否复制到要求的副本。

**`FLUSH_DISK_TIMEOUT` / `FLUSH_SLAVE_TIMEOUT` 怎么处理？** 传统客户端收到这些状态时，消息可能已经被 Broker 接收。记录发送结果，按业务需要重试，并保留相同的事件 ID。

[发送最佳实践](https://rocketmq.apache.org/docs/best-practice-consumer/) · [Controller 模式](https://rocketmq.apache.org/docs/deploymentOperations/03autofailover/)

## 消息重复消费

| 场景 | 为什么会重复 |
|------|--------------|
| Producer 超时后发送重试 | Broker 接收了第一次请求，Producer 又发了一次 |
| 业务提交后确认失败 | 状态已经更新，Broker 仍可能再次投递 |
| 消费处理超过不可见时长 | 消息重新可见，被另一个消费者领取 |
| 队列变更或主动回溯 | 新消费者从保存的进度继续，或历史消息被再次读取 |

## 幂等消费解决方案

同一条业务消息重复投递时，业务结果只生效一次。例如同一笔库存扣减重复投递三次，库存只扣减一次。

**统一流程**

1. **先校验。** 用稳定的业务事件 ID 判断这次业务操作是否已经成功。同一事件重发时沿用原 ID。
2. **确认已消费，直接 ACK。** 跳过业务逻辑。
3. **通过校验，执行业务。** 业务成功并提交后再 ACK。校验出错或业务失败时，按消费失败处理，等待重试。

**通用做法是消费记录表。** 用 `(consumer_group, event_id)` 建立唯一约束，在同一个数据库事务内插入消费记录并执行业务。命中这条唯一约束说明该组已经成功处理，直接 ACK。业务失败时，消费记录随事务一起回滚。

**业务唯一索引。** 例如聊天消息入库时，为业务表的 `message_id` 建立唯一索引。收到消息就尝试插入，提交成功后 ACK。若命中 `message_id` 的唯一约束，说明这条消息已入库，直接 ACK。其他写入错误按消费失败处理。

**业务状态机。** 例如收到支付成功事件时，用 `WHERE id = ? AND status = 'UNPAID'` 把订单更新为 `PAID`。更新成功并提交后 ACK。更新影响零行时，核对订单状态和支付流水。确认同一笔支付已处理后直接 ACK。订单不存在、已取消或支付流水无法匹配时，按业务规则处理。

如果业务操作调用外部支付或通知服务，把同一个幂等键传给下游。数据库事务只能覆盖本库里的修改。

## 消费失败、重试和 DLQ

**PushConsumer** 通过回调结果报告成功或失败。失败或超时后，Broker 按消费组策略安排重试。**SimpleConsumer** 成功后显式确认，超出不可见时长仍未确认时可以重新投递。

**DLQ（Dead-Letter Queue）** 保存超过重试次数的消息。排查时记录 Topic、Consumer Group、消息 ID、业务事件 ID 和失败原因。修复后按业务范围补处理，继续使用同一套幂等规则。

**消费重试与业务延迟消息有什么关系？** 重试用于恢复失败的投递，延迟消息用于触发预约好的业务动作，例如预约检查订单是否超时。

[RocketMQ 消费重试](https://rocketmq.apache.org/docs/featureBehavior/10consumerretrypolicy/)

## 顺序性保证

| 环节 | 传统队列顺序消费 | 5.x FIFO |
|------|------------------|----------|
| **Producer** | 按 `order_id` 等业务键选择同一队列，按业务顺序发送 | 使用 FIFO Topic，把 `order_id` 设为 Message Group，同组消息由生产端串行发送 |
| **Broker** | 按写入顺序向目标队列追加 | 为同组消息提供顺序投递 |
| **Consumer** | 使用顺序消费监听器，同一队列按顺序处理 | 同一 Message Group 按顺序处理并反馈结果。不同组可以并行 |

例如，订单 A 的「创建 → 付款 → 发货」需要保序。订单 B 可以并行处理。5.x FIFO 的顺序范围是 Message Group，同一消费组下的不同订单仍可并行。

**全局顺序怎么做？** 让事件经过单一的串行入口，传统模式使用单队列并顺序处理，5.x FIFO 使用同一个 Message Group。此时吞吐受串行链路限制。

[RocketMQ FIFO 消息](https://rocketmq.apache.org/docs/featureBehavior/03fifomessage/)

## 消息乱序原因与避免

| 原因 | 处理方式 |
|------|----------|
| 多个生产实例同时发送同一订单的事件 | 以业务状态变更顺序或版本号确定先后，由同一有序发送流依次发送 |
| 发送失败后，后续事件先于前序事件进入 Broker | 同一业务键串行推进，先处理前序事件的发送结果 |
| 队列扩容后，传统客户端按队列数取模的映射发生变化 | 队列迁移时保留稳定路由，或等旧队列上该业务键的在途消息处理完成再切换 |
| 监听器收到消息后立即交给线程池并返回成功 | 同组的业务处理完成后再确认。服务端顺序投递只有配合业务执行顺序才有效 |

**前一条一直失败会怎样？** FIFO 的后续同组消息会受到阻塞。前一条消息到达最终失败状态后，需要按业务规则处理，例如修复缺失状态，再决定如何补处理后续事件。

## 事务消息

**解决什么问题？** 以订单付款为例，订单服务提交本地支付状态后，需要通知库存和发货服务。事务消息协调的是**生产端本地事务结果和消息是否可见**。下游服务各自处理重试与幂等。

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant C as Consumer
    P->>B: 发送半消息
    B-->>P: 确认保存，消息暂不可消费
    P->>P: 执行本地事务
    alt 本地事务成功
        P->>B: Commit
        C->>B: 请求获取可消费消息
        B-->>C: 返回已提交的消息
    else 本地事务失败
        P->>B: Rollback
    else 未收到明确结果
        B->>P: 回查本地事务状态
        P-->>B: 返回 Commit、Rollback 或 Unknown
    end
```

**回查怎么写？** 用事件 ID 或订单 ID 查询已经持久化的事务结果。确认成功返回 Commit，确认失败返回 Rollback，暂时无法确定返回 Unknown。回查只读取结果，避免重复执行扣款。回查次数或等待期限受 Broker 配置约束。

**事务消息和 Outbox 怎么选？** 事务消息由 Broker 发起回查，生产服务提供事务状态查询。Outbox 在数据库的同一个事务内写入业务数据和待发送事件，由独立发布流程补发。两种方式的下游都需要幂等。

[RocketMQ 事务消息](https://rocketmq.apache.org/docs/featureBehavior/04transactionmessage/)

## 延迟消息

| 版本或客户端 | 发送时怎么设置 |
|-------------|----------------|
| **传统 4.x 用法** | 用 `setDelayTimeLevel` 选择延迟档位 |
| **5.x 时间戳方式** | 使用 DELAY Topic，设置预定投递的毫秒时间戳 |

**订单 30 分钟未支付自动取消怎么做？** 创建订单时发送延迟消息。到期后消费者检查订单状态，只允许仍处于待支付的订单进入取消状态，例如用带状态条件的更新。延迟时间表示消息何时开始可投递，实际处理时间还会受到积压、重试和故障恢复影响。

[4.x 延迟消息](https://rocketmq.apache.org/docs/4.x/producer/04message3/) · [5.x 延迟消息](https://rocketmq.apache.org/docs/featureBehavior/02delaymessage/)

## 多个异步任务如何按顺序执行，失败后如何继续

**核心设计思路**：由**状态机引擎（Engine）依据持久化状态逐级推进**——只有收到当前步骤的成功结果后，才触发下一步的执行指令。业务依赖由持久化状态机控制，因此使用普通消息即可保证执行顺序，无需把全部步骤塞进同一个顺序队列。

| 组件 | 核心职责 |
| --- | --- |
| **Engine（编排引擎）** | 持久化主流程与子步骤状态，消费 `TASK_RESULT`，按步骤顺序调度下一步 |
| **Worker（业务执行器）** | 消费 `TASK_EXECUTE`，以 `step_id` 幂等执行具体业务，发布 `TASK_RESULT` |
| **RocketMQ** | 解耦指令下发（`TASK_EXECUTE`）与结果回传（`TASK_RESULT`） |
| **MySQL + Outbox** | 将状态更新与待发消息绑定在同一本地事务内，防止提交状态后漏发消息 |

### 正常推进链路

```mermaid
sequenceDiagram
    participant E as Engine（状态机 + Outbox）
    participant MQ as RocketMQ
    participant W as Worker（业务 + Outbox）
    E->>E: 1. 同事务创建步骤（step1=RUNNING，其余=PENDING）并写 TASK_EXECUTE Outbox
    E->>MQ: 2. 发送 TASK_EXECUTE(task_id, step_id, attempt, action)
    MQ->>W: 3. 投递执行指令
    W->>W: 4. 同事务以 step_id 幂等执行业务并写 TASK_RESULT Outbox
    W->>MQ: 5. 发送 TASK_RESULT 成功后再 ACK TASK_EXECUTE
    MQ->>E: 6. 投递执行结果
    E->>E: 7. 同事务更新 step1=SUCCESS、step2=RUNNING 并写下一步 Outbox
    E->>MQ: 8. 发送 step2 的 TASK_EXECUTE 成功后再 ACK TASK_RESULT
```

### 四个阶段的关键约束

1. **创建并调度**：用 `(task_id, step_no)` 唯一约束固化步骤顺序。首步置 `RUNNING`（表示已安排发送指令），其余保持 `PENDING`，与 `TASK_EXECUTE` 的 Outbox 记录同事务提交。首步由 HTTP 入口创建时，通过 CDC（或后台扫表补偿）可靠发布 Outbox。
2. **执行并反馈**：Worker 以 `step_id` 为业务幂等键。本地数据库操作在同事务中通过唯一约束或条件更新抢占执行权，并写入 `TASK_RESULT` Outbox；提交后发送结果消息，收到 Broker 确认后再 ACK 入站指令。调用第三方接口时透传 `step_id` 作为幂等键，结果未知先反查再决定重试。
3. **接收结果并推进**：Engine 按 `(step_id, attempt)` 匹配当前轮次。条件更新当前步为 `SUCCESS`、下一步由 `PENDING` 改为 `RUNNING`，同事务写入下一步 Outbox；若是最后一步则更新主任务完成。事务提交后发完下一条指令再 ACK 结果消息。
4. **失败与断点恢复**：
   - **可重试短暂异常**：回滚本地事务不 ACK，由 RocketMQ 原样重投（保持原 `attempt`）。
   - **业务明确失败**：Worker 持久化本轮失败结果并发布 `TASK_RESULT`，Engine 将当前步标为 `FAILED`，后续步骤维持 `PENDING` 不推进。
   - **从失败点继续**：恢复时仅重新调度 `FAILED` 步骤，保留原 `step_id` 并将 `attempt + 1`，旧轮次的迟到结果会被 `(step_id, attempt)` 校验直接忽略。若消息耗尽重试进入 DLQ，按 `(step_id, attempt)` 核对实际状态后人工介入或触发 Saga 补偿。

### 为什么这套设计既不丢消息也不怕重复

- **不漏发**：每次状态变更与下一条待发消息都在同一个数据库事务提交，且必须等出站消息收到 Broker 成功确认后才 ACK 入站消息；发送失败时靠入站消息重投定位 `PENDING` Outbox 补发。
- **不重复执行**：Worker 用 `step_id` 幂等去重，Engine 用条件状态更新与 `attempt` 过滤重复或旧轮次结果，收到重复消息时跳过业务、仅补发尚未确认发出的下游 Outbox。

## Outbox 和 Inbox 怎么设计

### Outbox（发送记录）

Outbox 是生产侧的待发消息表。业务修改和待发送事件在同一个本地事务中提交，服务在提交后退出时，待发内容仍有持久化记录可供恢复。

| 字段 | 用途 |
|------|------|
| `event_id` | 业务事件 ID，主键。同一条事件重发时保持不变 |
| `topic`、`payload` | 目标 Topic 和待发送的完整消息内容 |
| `status` | `PENDING` 等待发送，`SENT` 已收到 Broker 的成功确认 |
| `source_event_id` | 可选，记录触发本次发送的入站事件 ID，重投时按此定位待发记录 |
| `created_at`、`sent_at` | 记录创建和成功发送的时间 |

1. 在业务事务内写入待发事件，提交后在事务之外发送。收到 Broker 的成功确认后标记 `SENT`。
2. 由入站消息触发的操作，发送成功后再 ACK 入站消息。发送失败或结果未知时，保留 `PENDING`，由入站消息重投触发补发。由 HTTP 等入口直接触发的操作，可以用 CDC 捕获已提交的 Outbox 插入事件，发布成功后再推进 CDC 的读取进度。
3. Broker 收到消息后，服务可能在标记 `SENT` 前退出。重发沿用原 `event_id`，消费端用它识别重复投递。

4. **兜底补偿（定时扫描）**：若未引入 CDC，也可通过后台定时任务分批扫描超过一定时间仍处于 `PENDING` 状态的记录并按指数退避重发。多实例部署时，需通过数据库乐观锁/状态抢占（或分布式锁）避免重复拉取同一批记录，并限制单批扫描量防止扫表拖垮数据库。

### Inbox（消费记录）

Inbox 是消费侧的去重记录。消费记录和业务修改在同一个本地事务中提交，使同一事件重复投递时，业务结果只生效一次。

| 字段 | 用途 |
|------|------|
| `consumer_group`、`event_id` | 联合主键。同一个消费组对同一事件只保留一条处理记录 |
| `processed_at` | 记录处理时间，用于排查和清理 |

1. 收到消息后，在本地事务中直接插入 Inbox 记录，利用唯一约束完成幂等校验。数据库异常时按消费失败处理。
2. 插入成功后执行业务。有后续事件时，在同一事务中写入 Outbox。业务失败时，Inbox 和业务修改一起回滚。
3. 如果事务已提交而 ACK 未送达，消息再次投递时会命中 Inbox 唯一约束。保留消费记录的时间要覆盖消息重投和计划内的回放期限。

**什么时候 ACK？** 只消费当前消息时，新消息在事务提交后 ACK，确认已处理的重复消息直接 ACK。消费回调还负责发送后续事件时，重复消息跳过业务操作，并先补发关联的 `PENDING` 事件，收到成功确认后再 ACK。

# 消息堆积

## 积压原因

| 位置          | 常见原因                      | 观察信号                        |
| ----------- | ------------------------- | --------------------------- |
| **生产端**     | 流量上涨、发送重试集中               | 入队速率增加，多个队列同时积压             |
| **消费端**     | 数据库或外部接口变慢、实例减少、并发不足      | 成功确认速率下降、处理耗时上涨             |
| **重试与顺序消息** | 某类消息反复失败，或同一消息组的前序事件迟迟未完成 | 重试量、DLQ 数量或单一业务键的等待时间增加     |
| **Broker**  | 磁盘、网络或 CPU 饱和，客户端连接异常     | 拉取与发送耗时上升，多个组同时受到影响         |
| **路由**      | 生产集中在特定队列，或某个业务键频率过高      | 个别队列或 FIFO Message Group 积压 |
|             |                           |                             |

## 排查步骤

1. **查看积压分布与速率**：检查消费组整体积压量、各队列积压分布（定位全局积压还是单队列/单 Message Group 热点）以及生产速率与消费确认速率的差值。
2. **检查消费者实例与重试队列**：确认消费者实例是否存活、是否发生频繁重平衡，同时检查重试队列和 DLQ 数量是否飙升，定位异常消息与消费逻辑报错。
3. **排查下游依赖耗时**：分析单条消息处理耗时，定位慢请求来源（如 MySQL 慢查询、循环执行 SQL、Redis 大 key 命令或外部接口超时）。
4. **评估并行度与扩容空间**：队列级客户端确认当前消费者实例数是否小于队列数；消息级客户端结合处理耗时与下游数据库承载余量，决定是否增加消费者实例或并发度。

## 解决方案（按场景选）

| 场景 | 处理方式 |
|------|----------|
| **流量峰值，消费资源有余量** | 增加实例或并发，观察成功确认速率与最老消息等待时间 |
| **数据库或外部接口已饱和** | 优化慢查询、减少重复调用，按下游可承受速率消费 |
| **单队列或单消息组压力集中** | 检查业务键和路由分布。在业务允许的范围内把独立实体分配到不同队列或消息组 |
| **异常消息反复重试** | 定位失败原因，监控重试次数和 DLQ。修复后按事件范围补处理 |
| **积压接近消息保留窗口** | 优先恢复消费与确认能力，同时检查磁盘余量，并评估是否需要调整保留时间 |

**怎么估算清理时间？** 例如，积压 60 万条，每秒新增 800 条，每秒成功处理 1,000 条。在速率稳定时，每秒净减少 200 条，预计需要约 50 分钟。计算使用成功处理速率，重复投递和失败尝试应另外观察。

## 加消费者能解决积压吗

- **队列级客户端**：还有可分配队列，消费端确实已达到处理上限，并且下游有余量时，加实例通常有效。例如同组四个队列、两个消费者，可以让更多实例分摊队列。
- **消息级客户端**：同一队列里的普通消息可以由多个实例并行处理。根据 Inflight、处理耗时和下游容量决定增加多少并发。
- **FIFO 热点组**：同一订单的事件必须依序处理。加实例可以接手其他订单，热点订单的处理速度取决于这条串行链路。
- **重试或下游瓶颈**：先降低失败率或处理耗时。通过增加实例扩大请求量，可能让数据库或外部接口进一步过载。

# 基础概念

## MySQL 存储引擎有哪些？InnoDB、MyISAM 区别？

| 对比项 | InnoDB | MyISAM |
|--------|--------|--------|
| 事务 | ✅ 支持 | ❌ 不支持 |
| 外键 | ✅ 支持 | ❌ 不支持 |
| 锁粒度 | 行锁 | 表锁 |
| 索引类型 | 聚簇索引（数据存在主键索引叶子节点） | 非聚簇索引（索引文件和数据文件分离） |
| 全文索引 | ✅ 支持（5.6+） | ✅ 支持 |
| 崩溃恢复 | ✅ 支持 crash recovery | ❌ 需要修复表 |
| 查询性能 | 一般 | 读多场景较快 |
| 适合场景 | 写入频繁、事务型 | 只读、大量 SELECT、数据仓库 |

## InnoDB 相比 MyISAM 优势在哪？

1. **支持事务和 ACID** —— 可以 commit、rollback，数据一致性有保障
2. **行级锁** —— 高并发写入时粒度更细，不像 MyISAM 锁表
3. **外键约束** —— 保证数据引用完整性
4. **崩溃恢复** —— 通过 redo log 恢复未完成的事务，MyISAM 损坏后需要 `repair table`
5. **聚簇索引** —— 索引和数据在一起，主键查询快

## 数据库三范式？日常开发一定要严格遵守吗？

| 范式               | 要求               | 举例                                |
| ---------------- | ---------------- | --------------------------------- |
| **1NF**（列不可分）    | 每个字段是原子值，不可再分    | 地址字段不应存"北京海淀"，应拆为省、市、区            |
| **2NF**（行可区分）    | 有主键，且非主键字段完全依赖主键 | 订单表里存了商品价格，价格依赖商品 ID 不依赖订单 ID，应拆表 |
| **3NF**（列不依赖非主键） | 不存在传递函数依赖        | 订单表里存了用户手机号（依赖用户 ID 不依赖订单 ID），应拆开 |

**日常开发不用严格遵守。** 通常做到 3NF 表会拆得很细，查询时需要大量 JOIN，性能差。实际开发中适当**反范式化**（冗余字段、宽表）以空间换时间更常见。

## 执行一条 SQL 语句，期间都发生了哪些事情？

```sql
SELECT * FROM user WHERE id = 1;
```

```
① 连接器：客户端和 MySQL 建立连接，校验用户名密码
② 查询缓存：检查是否命中缓存（MySQL 8.0 已废弃查询缓存）
③ 解析器：词法分析 + 语法分析，生成语法树
④ 预处理器：检查表、字段是否存在，权限校验
⑤ 优化器：选择用什么索引、JOIN 顺序，生成执行计划
⑥ 执行器：调用存储引擎接口执行，返回结果
```

```sql
UPDATE user SET name = '张三' WHERE id = 1;
```

```
①~⑤ 同上
⑥ 执行器找到 id=1 的记录
⑦ 存储引擎将 id=1 这行加载到内存 Buffer Pool
⑧ 写入 undo log（用于回滚）
⑨ 更新内存中的数据页
⑩ 写入 redo log（prepare 阶段）
⑪ 写入 binlog
⑫ 提交事务，redo log 进入 commit 阶段
```

# 事务

## 什么是事务？事务四大特性 ACID

事务是一组 SQL 操作，要么全部成功，要么全部失败回滚。四大特性：

| 特性 | 含义 |
|------|------|
| **A**（原子性） | 事务不可分割，要么全做要么全不做。通过 undo log 实现回滚 |
| **C**（一致性） | 事务前后数据状态一致，约束不被破坏。AID 保证了 C |
| **I**（隔离性） | 并发事务互不干扰。通过锁和 MVCC 实现 |
| **D**（持久性） | 事务提交后修改永久保存。通过 redo log 实现 |

## MySQL 四大事务隔离级别

| 隔离级别 | 脏读 | 不可重复读 | 幻读 |
|---------|:---:|:--------:|:---:|
| **READ UNCOMMITTED**（读未提交） | ❌ 可能 | ❌ 可能 | ❌ 可能 |
| **READ COMMITTED**（读已提交） | ✅ 解决 | ❌ 可能 | ❌ 可能 |
| **REPEATABLE READ**（可重复读） | ✅ 解决 | ✅ 解决 | ❌ 可能 |
| **SERIALIZABLE**（可串行化） | ✅ 解决 | ✅ 解决 | ✅ 解决 |

**InnoDB 默认隔离级别：REPEATABLE READ**

## 脏读、不可重复读、幻读

**脏读：** 事务 A 读到事务 B **未提交**的数据，B 回滚后 A 读到的就是脏数据。

```
事务 A                     事务 B
│                          │
│  SELECT age → 20        │
│                          │  UPDATE user SET age = 10
│                          │  （未提交）
│  SELECT age → 10 ← 脏读  │
│                          │  ROLLBACK（age 回滚到 20）
```

**不可重复读：** 同一事务内两次读取同一行，结果不一样（因为其他事务提交改了这行）。

```
事务 A                     事务 B
│                          │
│  SELECT age → 20        │
│                          │  UPDATE user SET age = 10
│                          │  COMMIT
│  SELECT age → 10 ← 不可重复读 |
```

**幻读：** 同一事务内两次范围查询，结果集行数不一样（因为其他事务**插入**了新行）。

```
事务 A                     事务 B
│                          │
│  SELECT * FROM user     │
│  WHERE age > 10 → 3 条   │
│                          │  INSERT INTO user (age=15)
│                          │  COMMIT
│  SELECT * FROM user     │
│  WHERE age > 10 → 4 条   ← 幻读（多了一条）
```

## 四大隔离级别分别能解决哪些问题？

| 隔离级别 | 防脏读 | 防不可重复读 | 防幻读 |
|---------|:-----:|:----------:|:-----:|
| READ UNCOMMITTED | ❌ | ❌ | ❌ |
| READ COMMITTED | ✅ | ❌ | ❌ |
| REPEATABLE READ | ✅ | ✅ | ❌（部分解决，见下文） |
| SERIALIZABLE | ✅ | ✅ | ✅ |

## 什么是幻读？怎么解决幻读？

幻读是同一事务内两次范围查询结果行数不同，多出来的行是其他事务**插入**的。

**InnoDB 在 REPEATABLE READ 下解决幻读的手段：**

1. **MVCC**（快照读）—— `SELECT` 走 MVCC，读事务开始时的快照，天然看不到其他事务插入的新行
2. **间隙锁（Gap Lock）** / **Next-Key Lock**（当前读）—— `SELECT ... FOR UPDATE`、`UPDATE`、`DELETE` 走当前读时，对扫描到的范围加间隙锁，阻止其他事务在范围内插入新行

## 可重复读隔离级别完全解决幻读了吗？

没有完全解决，需要分情况说明：

- **纯快照读（普通 `SELECT`）**：事务首次快照读生成 Read View 并全程复用，后续查询看不到其他事务新插入的行，不会出现幻读。
- **纯当前读（`SELECT ... FOR UPDATE`、`UPDATE`、`DELETE`）**：事务一开始就通过当前读对扫描范围加上 Next-Key Lock（记录锁 + 间隙锁），阻止其他事务在范围内插入新行，不会出现幻读。

**混用快照读与当前读时，依然会出现幻读，主要有两种场景：**

1. **先快照读，再 `UPDATE`，再快照读**：

```mermaid
sequenceDiagram
    participant A as 事务 A
    participant B as 事务 B
    A->>A: SELECT * FROM user WHERE age > 10（快照读，生成 Read View，得 3 行）
    B->>B: INSERT INTO user(age=15) 并 COMMIT
    A->>A: UPDATE user SET name='x' WHERE age > 10（当前读，修改 4 行，将新行 DB_TRX_ID 改为事务 A 的 ID）
    A->>A: SELECT * FROM user WHERE age > 10（快照读，复用原 Read View，得 4 行）
```

这里 **`UPDATE` 不会刷新事务 A 的 Read View**。事务 A 之所以在最后一次快照读中看到了事务 B 新插入的那一行，是因为 `UPDATE` 走当前读命中了该行，并将其隐藏字段 `DB_TRX_ID` 改写为事务 A 自身的事务 ID（`creator_trx_id`）。随后快照读复用旧 Read View 时，根据“本事务自身修改的记录对自己可见”的规则，该行便出现在结果集中。

2. **先快照读，再 `SELECT ... FOR UPDATE` 当前读**：首次快照读未加间隙锁，期间其他事务插入新行并提交后，后续当前读直接读取最新已提交版本，结果集也会多出新行。

**工程规避**：在需要严格避免幻读的事务中，起始查询就使用 `SELECT ... FOR UPDATE` 走当前读并加 Next-Key Lock，避免在同一个事务内先快照读再转当前读。

# MVCC

MVCC（Multi-Version Concurrency Control，多版本并发控制）是 InnoDB 实现事务隔离级别的核心技术，底层就三板斧：**隐式字段 + undo log 版本链 + Read View 可见性判断**。

**核心思想：** 每行数据维护多个版本，读不阻塞写，写不阻塞读。

### 快照读和当前读

**快照读：** 普通 `SELECT`，读的是事务开始时的快照，不加锁。

```sql
SELECT * FROM user WHERE id = 1;  -- 快照读，不加锁
```

**当前读：** 读取数据的最新版本，会加锁。

```sql
SELECT * FROM user WHERE id = 1 FOR UPDATE;  -- 当前读，加行锁
SELECT * FROM user WHERE id = 1 LOCK IN SHARE MODE;
UPDATE user SET name = 'B' WHERE id = 1;     -- 当前读
DELETE FROM user WHERE id = 1;               -- 当前读
```

### 三个隐式字段

InnoDB 的每行数据有三个隐藏字段：

| 字段 | 作用 |
|------|------|
| `DB_TRX_ID` | 最近修改这行的事务 ID |
| `DB_ROLL_PTR` | 指向 undo log 中该行上一个版本的指针（回滚指针） |
| `DB_ROW_ID` | 隐式自增 ID，没有主键时 InnoDB 用它生成聚簇索引 |

### undo log 和版本链

undo log 记录数据的历史版本。每次 `UPDATE` 或 `DELETE` 时，InnoDB 会把修改前的旧版本写入 undo log。

```
一行数据被修改 3 次后的版本链：

当前数据页                          undo log 版本链
┌──────────────┐                ┌──────────────┐
│ name='C'     │  DB_ROLL_PTR  │ name='B'     │
│ trx_id=103   │ ───────────→  │ trx_id=102   │
│              │                │              │
└──────────────┘                └──────┬───────┘
                                       │ DB_ROLL_PTR
                                       ↓
                                  ┌──────────────┐
                                  │ name='A'     │
                                  │ trx_id=101   │
                                  │              │
                                  └──────────────┘
```

通过 `DB_ROLL_PTR` 把所有版本串联起来，就形成了**版本链**。

### Read View

Read View 是事务执行快照读时生成的"快照"，记录当前活跃事务的信息，决定当前事务能看到哪个版本。

**四个核心字段：**

| 字段 | 含义 |
|------|------|
| `m_ids` | 当前活跃（未提交）的事务 ID 列表 |
| `min_trx_id` | `m_ids` 中最小的活跃事务 ID |
| `max_trx_id` | 下一个要分配的事务 ID（即最大事务 ID + 1） |
| `creator_trx_id` | 当前创建 Read View 的事务 ID |

**可见性规则（按以下顺序依次判断该版本记录的 `DB_TRX_ID`）：**

1. **`DB_TRX_ID == creator_trx_id`** → 可见（当前事务自己修改的版本）。
2. **`DB_TRX_ID < min_trx_id`** → 可见（修改该版本的事务在生成 Read View 前早已提交）。
3. **`DB_TRX_ID >= max_trx_id`** → 不可见（修改该版本的事务在生成 Read View 之后才开启）。
4. **`min_trx_id <= DB_TRX_ID < max_trx_id`** → 检查 `DB_TRX_ID` 是否在 `m_ids` 列表中：
   - 在 `m_ids` 中 → 不可见（生成 Read View 时该事务仍未提交）。
   - 不在 `m_ids` 中 → 可见（生成 Read View 时该事务已经提交）。

**如果当前版本不可见，则顺着 `DB_ROLL_PTR` 指向的 `undo log` 版本链继续检查上一版本，直到找到第一条可见的版本（或到达链尾返回空）。**

### MVCC 怎么实现不同隔离级别

**READ COMMITTED：** 每次 SELECT 都重新生成 Read View，所以能读到其他事务已提交的修改（不可重复读的原因）。

**REPEATABLE READ：** 事务内第一次 SELECT 时生成 Read View，之后**复用同一个 Read View**，所以整个事务期间看到的数据版本一致（可重复读的原因）。

```
READ COMMITTED：          REPEATABLE READ：
事务 A                   事务 A
│                        │
├─ SELECT → 生成 RV1     ├─ SELECT → 生成 RV ← 一直用这个
│                        │
├─ 事务 B COMMIT         ├─ 事务 B COMMIT
│                        │
├─ SELECT → 生成 RV2     ├─ SELECT → 复用上次的 RV
│  看到 B 的修改 ✅       │  看不到 B 的修改 ✅
```


# 日志

## MySQL 三大日志：redo log、undo log、binlog 各自作用

| 日志 | 所属层 | 日志类型 | 记录内容 | 主要作用 |
|------|--------|---------|---------|---------|
| **redo log** | InnoDB 存储引擎层 | 物理日志 | 数据页做了什么修改 | 崩溃恢复（crash recovery），保证持久性 D |
| **undo log** | InnoDB 存储引擎层 | 逻辑日志 | 修改前的旧值 | 事务回滚 + MVCC 版本链，保证原子性 A、隔离性 I |
| **binlog** | MySQL Server 层 | 逻辑日志 | 所有修改数据的 SQL/行变更 | 主从复制、基于时间点的数据恢复 |

- **redo log（重做日志）**：记录"数据页上的改动"，大小固定、循环写，写满会覆盖。用于崩溃后把没刷盘的数据页重放出来。
- **undo log（回滚日志）**：记录"修改前的旧值"，事务回滚时靠它恢复原值；MVCC 里通过 `DB_ROLL_PTR` 串成版本链实现多版本读。
- **binlog（归档日志）**：记录"所有增删改语句"，追加写、不会覆盖。从库靠它同步，误删数据靠它恢复。

## redo log 为什么能保证事务崩溃恢复？WAL 机制

**WAL（Write-Ahead Logging，预写日志）**：核心是**先写日志，再写磁盘数据**。

```
普通思路：每次修改直接刷数据页到磁盘（随机写，慢）

WAL 思路：
① 修改内存 Buffer Pool 中的数据页（脏页，先不刷盘）
② 把"数据页做了什么修改"顺序写入 redo log（顺序写，快）  ← 关键
③ 后台线程慢慢把脏页刷到磁盘（异步）
```

**为什么能崩溃恢复：** 事务提交时，只要 redo log 已落盘，即使数据页还没来得及刷盘、机器就崩溃了，重启后 InnoDB 会拿着 redo log **重放（redo）**已提交事务的修改，把数据页恢复到崩溃前的状态。

**为什么快：** redo log 是**顺序写磁盘**（追加），而刷数据页是**随机写**（16KB page 分散在磁盘各处），顺序写比随机写快几个数量级。

**关键点：** 事务提交时必须保证 redo log 与 binlog 状态一致，两份日志分属 InnoDB 引擎层与 Server 层，需要通过内部 XA 两阶段提交（2PC）协调持久化顺序。

## binlog 是什么？格式 statement /row/mixed 区别

binlog 是 **Server 层**的逻辑日志，记录所有修改数据的操作，是主从复制和数据恢复的依据。

| 格式            | 记录内容                          | 优点          | 缺点                                         |
| ------------- | ----------------------------- | ----------- | ------------------------------------------ |
| **statement** | 记录 SQL 语句原文                   | 日志体积小       | 部分函数（`NOW()`、`UUID()`、`LIMIT`）在从库执行结果可能不一致 |
| **row**       | 记录每一行数据的变更前后值                 | 精确，主从一定一致   | 日志体积大，尤其批量更新                               |
| **mixed**     | 默认 statement，遇可能不一致的语句自动切 row | 折中，兼顾体积和一致性 | 实现复杂                                       |

**推荐用 row**：MySQL 8.0 默认就是 row，因为一致性优先，日志体积大可以接受。

## redo log 和 binlog 区别？

| 对比项 | redo log | binlog |
|--------|----------|--------|
| 所属层 | InnoDB 存储引擎层 | Server 层 |
| 日志类型 | 物理日志（记录数据页修改） | 逻辑日志（记录 SQL/行变更） |
| 写入方式 | 循环写，空间固定写满覆盖 | 追加写，写满切新文件 |
| 大小 | 固定（`innodb_log_file_size`） | 无限增长 |
| 用途 | 崩溃恢复 | 主从复制、数据恢复 |
| 事务性 | 一个事务可对应多条 | 一个事务对应一个完整的 binlog 事件 |

## 事务提交时 redo log、binlog 两阶段提交原理

**问题：** 事务提交需要同时持久化 InnoDB 的 redo log 与 Server 层的 binlog。如果只写完其中一份就发生崩溃，重启恢复后会导致主库数据与依赖 binlog 同步的从库数据不一致。

**内部 XA 两阶段提交（2PC）流程（两份日志通过唯一事务标识 `XID` 关联）：**

1. **执行阶段**：修改 Buffer Pool 中的数据页，写入 undo log。
2. **Prepare 阶段（InnoDB）**：将修改记录写入 redo log 并标记为 `PREPARED` 状态，刷入磁盘（依赖 `innodb_flush_log_at_trx_commit = 1`）。
3. **Commit 阶段第一步（Server 层）**：将携带相同 `XID` 的完整事务事件写入 binlog 并刷入磁盘（依赖 `sync_binlog = 1`）。
4. **Commit 阶段第二步（InnoDB）**：在 redo log 中写入该事务的 `COMMITTED` 标记，事务提交完成并返回客户端。

**崩溃恢复时的判定逻辑：**

| 崩溃时日志状态 | 恢复动作 | 原因 |
|-----------|---------|------|
| redo log 为 `PREPARED`，binlog 中**不存在**该 `XID` 的完整记录 | **回滚** | binlog 未写完，从库不会同步该事务，主库回滚保持一致 |
| redo log 为 `PREPARED`，binlog 中**存在**该 `XID` 的完整记录 | **提交** | binlog 已完整持久化，从库会重放该事务，主库直接提交保持一致 |

因此，崩溃恢复时判断一个 `PREPARED` 事务提交还是回滚的核心依据，在于 binlog 中是否存在对应 `XID` 的完整记录。通过两阶段提交，主库崩溃恢复结果与从库复制结果始终保持一致。

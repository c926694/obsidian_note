# Hermes Agent 外部记忆体系：MemoryProvider、MemoryManager 与 Mem0 集成

> **核心主线**：Hermes Agent 通过 `MemoryProvider` 抽象接口与 `MemoryManager` 统一编排器隔离外部记忆后端，在保留 Prefix Cache 稳定的前提下完成轮前召回注入、流式围栏清洗、密钥脱敏、故障熔断与轮后异步同步。  
> **本篇目标**：理解单外部供应商约束、双阶段预取（`prefetch` / `queue_prefetch`）与异步写入（`sync_turn`）的完整链路，掌握基于 TypeScript（Fastify + OpenAI SDK）构建可插拔外部记忆层的设计方法。  
> **涵盖视频**：`BV1U6Kr6UEQp`（06.1.2 Agent 外部 Memory）、`BV15E3o62EqE`（11.1 外部 Memory Mem0）、`BV1UqMQ67EAU`（11.2 外部 Memory 源码）、`BV169MQ6iEYD`（11.3 Provider 源码）、`BV1L6MD64EaR`（11.4 Manager 源码）、`BV1fJM96iEKN`（11.5 选修 Prompt 与生命周期）。  
> **对照源码**：`agent/memory_provider.py`、`agent/memory_manager.py`、`agent/memory_context.py`、`agent/system_prompt.py`。

---

## 1. 为什么在内置记忆之外引入外部记忆层

Hermes 内置了基于 Markdown 的 `MEMORY.md` / `USER.md` 以及基于 SQLite 的会话原文存储。文件记忆适合保存体量小、需要每轮全量注入的核心事实；SQLite 擅长按关键字快速检索历史消息。但当用户跨月积累数百次会话、提出语义模糊的跨会话问题时，纯关键字检索难以命中语义相近的表述，全量注入所有事实又会迅速耗尽上下文窗口。

外部记忆后端（例如 Mem0 自托管版本，结合向量库 Qdrant、Embedding 模型与事实抽取 LLM）承担了语义检索与自动事实沉淀的职责。Hermes 的架构将内部记忆与外部记忆解耦：内置存储始终作为基础层运行，外部供应商以插件方式按需挂载，中小型业务场景可以直接关闭外部供应商，仅依靠内置存储运行。

> **核心结论**：内置文件与 SQLite 负责确定性事实与原文归档，外部记忆插件负责跨会话语义检索与自动事实抽取，两者叠加协作。

---

## 2. 整体生命周期与数据流

在一轮完整的用户交互（Turn）中，外部记忆沿着三条边界介入 Agent 主循环：会话启动时拼装静态提示词、每轮请求前拉取动态召回并注入用户消息围栏、每轮回复完成后在后台线程异步写入并预热下一轮缓存。

```mermaid
sequenceDiagram
    participant User as "用户消息"
    participant Loop as "ConversationLoop"
    participant Mgr as "MemoryManager"
    participant Gate as "_StuckCallGate 熔断门控"
    participant Ext as "External MemoryProvider (如 Mem0)"
    participant LLM as "OpenAI 兼容模型"

    Note over Loop,Mgr: 会话启动阶段（仅执行一次，压缩后重建）
    Loop->>Mgr: build_system_prompt()
    Mgr->>Ext: system_prompt_block()
    Ext-->>Loop: 静态外部记忆使用说明（冻结进 System Prompt）

    Note over User,LLM: 单轮对话前（Turn Start）
    User->>Loop: 发送本轮输入
    Loop->>Mgr: on_turn_start() + prefetch_all(query, session_id)
    Mgr->>Mgr: is_trivial_prompt() 过滤无语义短语
    Mgr->>Gate: 检查超时熔断与在途并发数
    Gate->>Ext: prefetch(clean_query, session_id)
    Ext-->>Mgr: 返回预热缓存或向量检索结果
    Mgr->>Mgr: build_memory_context_block() 去重并包裹围栏
    Loop->>LLM: System Prompt(冻结) + 历史 + User(附加 memory-context 围栏)
    LLM-->>Loop: 流式输出（经 StreamingContextScrubber 清洗围栏标签）

    Note over Loop,Ext: 单轮对话结束后（Turn Finalize，中断轮次跳过）
    Loop->>Mgr: sync_all() + queue_prefetch_all()
    Mgr->>Mgr: _redact_for_provider() 密钥脱敏
    Mgr-->>Ext: 单 Worker 后台线程串行执行 sync_turn() 与 queue_prefetch()
```

视频演示了基于 Mem0 OSS 自托管的典型配置（`mem0.json`）：
+ **事实抽取模型（LLM）**：例如 DeepSeek Chat，用于把原始对话提炼成结构化事实条目，避免把冗长闲聊直接塞进向量库。
+ **向量化模型（Embedding）**：可对接 OpenAI Embedding 或本地 Ollama 轻量模型。
+ **向量存储（Vector Store）**：例如本地 Qdrant，存储向量与元数据并支持 Top-K 语义检索。

> **核心结论**：外部记忆绝不在对话热路径上做阻塞式写入，召回走用户消息围栏注入，写入与下轮预热走后台异步队列。

---

## 3. MemoryProvider 抽象基类规范（`agent/memory_provider.py`）

为了同时支持内置存储与社区生态中的多种外部记忆引擎，`agent/memory_provider.py` 定义了 `MemoryProvider(ABC)` 抽象基类，彻底隔离记忆实现与 Runtime 主循环。

### 3.1 核心生命周期方法

| 方法 | 调用时机 | 关键约束与工程要点 |
| --- | --- | --- |
| `name` / `is_available()` | 启动探测阶段 | 只检查配置与依赖，禁止发起网络请求；返回 `False` 则不激活 |
| `initialize(session_id, **kwargs)` | Agent 初始化时 | 绑定当前 Profile 的 `hermes_home`、凭证与连接；支持 `agent_context`（`primary` / `subagent` / `cron` / `flush`），非主会话跳过写入 |
| `system_prompt_block()` | 会话启动组装 SP 时 | 只返回静态说明（如指导模型如何调用 `memory_search`），禁止塞入动态召回结果 |
| `prefetch(query, session_id)` | 每轮请求 LLM 前 | 必须低延迟返回；优先读取上一轮预热的缓存或执行受超时控制的快速检索 |
| `queue_prefetch(query, session_id)` | 每轮回复完成后 | 在后台为下一轮预热召回缓存，供下轮 `prefetch()` 立即消费 |
| `sync_turn(user, assistant, messages)` | 每轮正常结束后 | 非阻塞持久化本轮对话与事实抽取；被用户中断的半成品回复会被跳过，防止脏状态污染记忆库 |
| `get_tool_schemas()` / `handle_tool_call()` | 工具注册与分发时 | 按 OpenAI Function Calling 格式暴露工具（如 `memory_search`），返回值必须为 JSON 字符串 |
| `shutdown()` | 会话或进程退出时 | 排空后台任务队列、关闭连接 |

### 3.2 可选扩展钩子与复用约束

`MemoryProvider` 还提供多类可选钩子：`on_turn_start`、`on_session_end`（仅在会话真正结束时触发）、`on_session_switch`（处理 `/resume`、`/new`、`/branch` 导致的 `session_id` 切换）、`on_pre_compress`（在上下文压缩前抢救即将被折叠的旧消息洞见，支持 v2 checkpoint 协议）、`on_delegation`（父 Agent 观察子 Agent 委托结果）以及 `on_memory_write`（镜像同步内置记忆工具的增删改操作）。

源码注释特别强调了多 Profile 复用规范：一个网关进程可能同时服务多个 Profile，每个 `MemoryManager` 必须持有独立的 `MemoryProvider` 实例，禁止把连接或路径存在模块级全局变量里，且所有后台线程必须通过 `spawn_context_thread` 复制 `contextvars`，防止后台任务读错 Profile 目录或密钥作用域。

> **核心结论**：`MemoryProvider` 将外部记忆收敛为“静态指令 + 动态预取 + 异步同步 + 工具暴露 + 生命周期钩子”五组清晰接口，实现与主循环零耦合。

---

## 4. MemoryManager 编排核心与生产级防护（`agent/memory_manager.py`）

`MemoryManager` 是 Runtime 中唯一的记忆编排入口。对比视频讲解与官方最新源码，以下六个工程机制在生产环境中至关重要：

### 4.1 单外部供应商限制（One External Provider）

`add_provider()` 始终接受内置 `builtin` 供应商并放在首位，但通过 `_has_external` 标志强制**同一时刻最多注册一个外部记忆供应商**。如果配置了第二个外部供应商，管理器直接记录警告并拒绝注册，从而避免多套外部记忆工具 Schema 膨胀以及相互冲突的记忆写入。

### 4.2 语义短语过滤与 Skill 脚手架清洗

+ **无语义输入短路**：`is_trivial_prompt()` 使用正则过滤空输入、斜杠命令以及 `ok`、`thanks`、`hi`、`continue` 等单短语回复，直接跳过外部召回，既省一次往返延迟，又防止无关旧记忆干扰简单确认。
+ **Skill 脚手架剥离**：当用户输入触发 Skill 模板展开时，`prefetch_all()` 与 `sync_all()` 会先调用 `extract_user_instruction_from_skill_message()` 提取用户的原始指令；如果展开后没有实质用户指令则跳过本轮外部召回，避免把大段 Skill 文档误当作检索词污染向量查询。

### 4.3 为什么必须把召回塞进 User 围栏，严禁修改 System Prompt

这是 Hermes 在多集视频和源码中反复强调的核心不变量：
+ `System Prompt` 在会话启动时构建一次并冻结（仅在发生上下文压缩后重建），这样才能最大化命中上游模型的 **Prompt Prefix Cache（前缀缓存）**，大幅降低首字延迟与输入费用。
+ 每轮动态召回的外部记忆由 `build_memory_context_block()` 包裹在 `<memory-context>...</memory-context>` 围栏中，拼装到当前轮次的 `user` 消息里，完全不触碰 `System Prompt`。
+ 同时 `_drop_repeated_recall_lines()` 会在同一节内按行去重，防止多源合并后的重复记忆写入消息记录并在后续每轮请求里反复消耗 Token。

### 4.4 流式输出防泄露清洗（`StreamingContextScrubber`）

模型偶尔会在回复中复述输入里的 `<memory-context>` 块。由于流式响应（SSE）按 Token 分片推送，开闭标签可能横跨两个相邻分片，普通字符串正则替换无法拦截。`agent/memory_context.py` 实现了状态机 `StreamingContextScrubber`：在缓冲区末尾保留可能是标签前缀的尾部字符直到下一分片到来确认，一旦进入标签区间即吞掉内部内容，流结束 `flush()` 时直接丢弃未闭合区间，确保内部记忆围栏永不泄露到前端界面。

### 4.5 单 Worker 后台串行化与故障熔断（`_StuckCallGate`）

视频提到历史线上事故：云端外部记忆接口曾经阻塞高达 298 秒，如果放在主循环同步执行，用户明明已经看到完整回答，前端加载状态却持续旋转数分钟。

Hermes 在 `MemoryManager` 中用两层机制彻底解决这一问题：
1. **单 Worker 后台线程池**：`sync_all()` 与 `queue_prefetch_all()` 提交到懒加载的单线程 `ThreadPoolExecutor`。既完全不阻塞主循环返回，又天然保证 Turn N 的写入先于 Turn N+1 执行，省去供应商内部的并发写锁；退出时 `shutdown_all()` 设定 5 秒排空上限（`_SYNC_DRAIN_TIMEOUT_S = 5.0`），超时即放弃残留后台任务防止进程卡住。
2. **进程级熔断门控（`_StuckCallGate`）**：按 `(hermes_home, provider_name)` 维度统计超时调用。一旦超过 `_MAX_STUCK_CALLS = 4` 次逾期调用，门控立即熔断拒绝新请求，每 `_PROBE_INTERVAL_S = 60.0` 秒仅放行 1 次半开探测，且在途总数上限为 `_MAX_INFLIGHT_CALLS = 16`。同时任意单个供应商抛异常都会被 `_each_provider()` 捕获记录，绝不拖垮其他供应商或主对话。

### 4.6 出口密钥脱敏（`_redact_for_provider`）

由于外部记忆供应商会把传入的文本持久化到第三方向量库，`MemoryManager` 在把任何数据（轮次消息、检索词、工具参数、压缩上下文）交给外部供应商前，全部强制经过 `_redact_for_provider()` 脱敏。更细致的防护在于“学习式二次擦除”：只要第一遍脱敏在工具输出里识别出某段高熵密钥，算法会记录该值并在整份消息文本中进行第二遍全量替换，防止模型在正文回复里裸复述该密钥时发生泄露。

> **核心结论**：`MemoryManager` 承担了路由隔离、前缀缓存保护、流式标签清洗、出口脱敏、串行异步入库与超时熔断六大生产级治理能力。

---

## 5. 外部记忆相关 Prompt 设计要点

在多轮外部记忆场景下，光靠每轮自动 `prefetch` 往往不足以回答复杂的多跳问题。Hermes 通过三类提示词引导模型正确使用外部记忆：
1. **外部供应商静态指引（`system_prompt_block`）**：告知模型当前已启用跨会话持久记忆，凡是依赖历史背景、用户习惯或过往事件的问题，回答前必须调用 `memory_search` 工具；面对多部分或多跳问题，应换用不同关键词角度多次检索，避免单次检索漏召回。
2. **记忆写入黄金准则（`MEMORY_GUIDANCE`）**：明确“存什么、不存什么、怎么写”——优先保存能减少用户下次重复纠正的长期事实、环境细节与稳定约定；禁止保存短期任务进度、一次性日志、临时待办或一周后即失效的编号（这类信息交给 `session_search` 检索历史原文）；条目必须写成客观陈述句，避免祈使句。
3. **后台审查提示词（`background_review`）**：在非中断轮次结束后，可选触发独立的短审查流程，判断本轮是否出现值得沉淀的新用户画像或稳定事实。

> **核心结论**：自动预取解决“基础背景零感知召回”，静态指引配合 `memory_search` 工具解决“复杂多跳按需深查”，写入准则解决“记忆库信噪比退化”。

---

## 6. TypeScript（Fastify + OpenAI SDK）复刻设计映射

在全 TypeScript 技术选型中（后端 Fastify + OpenAI SDK，前端 React + TS），可以直接把 Hermes 的外部记忆架构映射为以下模块化设计，无需引入重量级编排框架：

### 6.1 模块划分建议

+ `src/memory/types.ts`：`MemoryProvider` 接口、`RecallStatus`、`TurnSyncPayload`、`MemoryContextBlock` 类型定义。
+ `src/memory/manager.ts`：`MemoryManager` 类，负责单外部供应商注册、串行异步队列（基于 Promise 链或轻量任务队列）、`StuckCallGate` 熔断器与超时控制。
+ `src/memory/scrubber.ts`：`buildMemoryContextBlock()` 去重围栏构造与 `StreamingContextScrubber` 流式 SSE 标签清洗器。
+ `src/memory/redactor.ts`：`redactForProvider()` 出口密钥脱敏（含正则 + 二次学习擦除）。
+ `src/memory/providers/pgvector-provider.ts` 或 `mem0-provider.ts`：具体外部记忆供应商实现（利用 OpenAI SDK 调用 Embedding 与事实抽取 LLM，写入 PostgreSQL `pgvector` 或 Qdrant/Mem0）。

### 6.2 核心 TypeScript 接口定义

```ts
import type OpenAI from "openai";

// 记忆提供方基础接口，隔离具体存储后端与主循环
export interface MemoryProvider {
  readonly name: string;
  isAvailable(): boolean;
  initialize(ctx: MemoryInitContext): Promise<void>;
  systemPromptBlock(): string;
  prefetch(query: string, sessionId: string): Promise<string>;
  queuePrefetch(query: string, sessionId: string): Promise<void>;
  syncTurn(payload: TurnSyncPayload): Promise<void>;
  getToolSchemas(): OpenAI.Chat.Completions.ChatCompletionTool[];
  handleToolCall(toolName: string, args: Record<string, unknown>): Promise<string>;
  onPreCompress?(messages: OpenAI.Chat.Completions.ChatCompletionMessageParam[]): Promise<string>;
  shutdown(): Promise<void>;
}

export interface MemoryInitContext {
  sessionId: string;
  userId: string;
  agentContext: "primary" | "subagent" | "cron";
}

export interface TurnSyncPayload {
  sessionId: string;
  userContent: string;
  assistantContent: string;
  messages: OpenAI.Chat.Completions.ChatCompletionMessageParam[];
}
```

### 6.3 Node.js 串行异步队列与熔断要点

在 Node.js 单线程事件循环中，不需要 Python 的 `ThreadPoolExecutor`，可以用“按 `sessionId` 或供应商维度的 Promise 串行链 + `AbortSignal.timeout()`”实现等价的顺序写入与超时保护：

```ts
// 保证同一会话 Turn N 的异步写入先于 Turn N+1 完成，且不阻塞 SSE 结束
export class SerialMemoryQueue {
  private tail: Promise<void> = Promise.resolve();

  enqueue(task: () => Promise<void>): void {
    this.tail = this.tail
      .then(() => task())
      .catch((err) => {
        // 单个异步记忆任务失败仅记录日志，避免中断后续队列
        console.error("[MemoryQueue] background task failed:", err);
      });
  }

  async drain(timeoutMs: number): Promise<void> {
    await Promise.race([
      this.tail,
      new Promise<void>((resolve) => setTimeout(resolve, timeoutMs)),
    ]);
  }
}
```

在 Fastify 的 SSE 路由中：模型流式输出每生成一个 `delta.content`，先经过 `StreamingContextScrubber.feed(delta)` 清洗 `<memory-context>` 标签再推送给前端；流正常结束后立刻关闭 SSE 响应，同时通过 `memoryManager.syncAll()` 与 `queuePrefetchAll()` 触发后台异步同步。如果前端断开连接（`request.raw.on("close")` 触发中断标志），则直接跳过 `syncAll()` 防止残缺回答污染外部向量库。

> **核心结论**：用 TypeScript 实现时，核心在于保留 `MemoryProvider` 抽象、Prompt 前缀冻结、流式围栏清洗、Promise 串行队列和超时熔断五个关键支点。

---

## 7. 模块核心机制小结

| 机制/概念 | 解决的问题 | 一句话要点 |
| --- | --- | --- |
| `MemoryProvider` 接口 | 不同外部记忆后端（Mem0/向量库）耦合主循环 | 抽象为静态说明、轮前预取、轮后同步与工具调用四组标准方法 |
| 单外部供应商约束 | 多外部插件导致工具 Schema 膨胀与写入冲突 | 内置存储常驻，外部记忆插件同一时刻最多激活一个 |
| User 围栏注入（`<memory-context>`） | 每轮改写 System Prompt 会击穿上游 Prefix Cache | 静态说明冻结进 System Prompt，动态召回包裹进本轮 User 消息 |
| `StreamingContextScrubber` | 流式分片推送时普通正则无法拦截跨片记忆标签 | 状态机缓存潜在标签尾缀，完整吞掉记忆围栏避免泄露给前端 |
| 单 Worker 异步队列 + `_StuckCallGate` | 慢外部记忆接口拖垮对话响应甚至耗尽并发资源 | 轮后串行异步写入保证顺序，超时累积自动熔断并定期半开探测 |
| `_redact_for_provider` | 敏感凭证随对话同步泄露到第三方向量存储 | 出口强制脱敏并对捕获到的密钥执行全文二次擦除 |

---

## 8. 高频面试自测题（含答案）

1. **为什么 Hermes 把外部记忆召回注入到当前轮次的 `user` 消息围栏里，禁止放进 `System Prompt`？**

**答案：** 核心原因是为了保护上游大模型的 Prompt Prefix Cache（前缀缓存）命中率。`System Prompt` 位于整个请求消息列表的最前端，只要其字节内容在会话内保持完全冻结，后续每一轮对话都能命中前缀缓存，显著降低延迟与输入成本；如果每轮把变化不定的动态召回记忆拼进 `System Prompt`，就会导致每轮缓存全部失效。将静态记忆使用说明留在 `System Prompt`，把动态召回包裹在 `<memory-context>` 围栏中附加到本轮 `user` 消息，既能让模型读取背景知识，又保持了系统前缀稳定。

2. **外部记忆写入为什么必须采用“单 Worker 异步队列”？直接放主循环或开无限制并发有什么问题？**

**答案：** 直接放在主循环同步执行会导致严重的尾延迟问题，例如外部向量库或事实抽取 LLM 响应耗时数十秒甚至数分钟时，用户已看到回答但界面仍长期卡在运行状态。如果改为完全无序的自由并发异步写入，则可能出现 Turn N+1 的记忆写入抢先于 Turn N 完成，导致同一实体的事实更新被旧轮次覆盖。采用单 Worker 串行异步队列既能把慢 IO 彻底移出对话热路径，又能严格保证同一会话内各轮次按先后顺序持久化，配合进程级熔断器还能防止后端故障拖垮服务。

3. **Hermes 的 `prefetch` 与 `queue_prefetch` 为什么要分为两个阶段配合？**

**答案：** 这是为了用“轮后预热”换取“下轮零等待”。`prefetch` 在每轮调用主模型之前执行，位于用户等待首字响应的关键路径上，因此要求极低延迟；由于多轮对话的相邻轮次通常具有强主题相关性，Hermes 在上一轮回复完成后调用 `queue_prefetch` 在后台提前做一次召回并缓存结果，下一轮用户输入到达时 `prefetch` 可以直接命中缓存或快速补全，同时配合 `is_trivial_prompt` 跳过 `ok`、`谢谢` 这类无语义输入，进一步减少不必要的检索耗时。

4. **在流式输出（SSE）架构下，如何防止注入给模型的 `<memory-context>` 内部围栏标签意外泄露到前端？**

**答案：** 不能只在最终文本上做一次性正则替换，因为 SSE 按 token 增量推送，`<memory-context>` 开标签或闭标签很可能被切分在两个连续的 chunk 中，一旦前半截推给前端就无法撤回。正确做法是参考 Hermes 的 `StreamingContextScrubber` 实现流式状态机：在未进入标签区间时，检查当前缓冲末尾是否匹配 `<memory-context>` 的任意前缀并暂存等待下一个 chunk 确认；一旦识别完整开标签即切入吞噬状态，直到匹配闭标签才恢复输出，流结束 `flush` 时若仍处于未闭合状态则直接丢弃暂存尾部。

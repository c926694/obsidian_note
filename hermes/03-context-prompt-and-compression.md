# Hermes Agent 上下文构建、Prompt 分层组装与压缩机制

> **核心主线**：Hermes Agent 将请求上下文严格划分为“会话级冻结的 System Prompt 三层结构”与“轮次级动态演进的消息历史”，通过零 LLM 成本的工具输出剪枝、头尾保护的增量结构化摘要与完善的失败冷却兜底，在长会话中兼顾 Prompt Prefix Cache 命中率与上下文窗口稳定性。  
> **本篇目标**：掌握 System Prompt 的三层分层冻结机制、项目上下文文件的安全扫描与截断策略、两阶段上下文压缩管线（先工具剪枝再辅助模型摘要）以及 TypeScript（Fastify + OpenAI SDK）的复刻设计。  
> **涵盖视频**：`BV1YCNX6HEZp`（02 上下文构建）、`BV1qqNX6xEjs`（03 上下文压缩）、`BV1CQKr6gEpq`（06.1.3 Memory 压缩机制源码）、`BV1aU3x6RExQ`（08.1 Prompt 设计）、`BV1D53t6dEWm`（08.2 Prompt 详解上）、`BV1w83t62Eo1`（08.3 Prompt 详解下）。  
> **对照源码**：`agent/system_prompt.py`、`agent/prompt_builder.py`、`agent/context_engine.py`、`agent/context_compressor.py`、`agent/context_compressor_prune.py`、`agent/context_compressor_tail.py`。

---

## 1. 上下文构建的两个维度：会话级冻结与轮次级动态组装

在多轮 Agent 交互中，许多早期实现会在每一轮都重新读取磁盘文件、拼接最新时间戳和实时记忆去生成全新的 `System Prompt`。这种做法会直接击穿上游模型服务商的 Prompt Prefix Cache（前缀缓存），导致每一轮都要按全价重新计算前面数千乃至数万 Token 的 Prefill，同时引发首字延迟抖动。

Hermes 将上下文构建严格划分为两个生命周期维度：
+ **会话启动期（Session 级）**：仅执行一次磁盘读取与组装，将完整的 `System Prompt` 生成并缓存为冻结快照（Frozen Snapshot），保存在 `_cached_system_prompt` 中。同一会话后续无论进行多少轮交互，哪怕中途 `memory` 工具把新内容写入了磁盘上的 `MEMORY.md` 或 `USER.md`，当前会话的 `System Prompt` 依然保持旧快照不变。只有在**新建会话**或**触发上下文压缩**时，才会显式重建并刷新 `System Prompt`。
+ **单轮请求期（Turn 级）**：在冻结的 `System Prompt` 之后，按顺序拼接历史对话消息（必要时先经过剪枝或压缩）、本轮用户输入以及动态召回的外部记忆围栏，再连同工具定义列表（Tools Schema）一并发送给模型。

> **核心结论**：稳定的系统前缀全程冻结保缓存，动态变化的对话历史与单轮外部召回放在消息尾部演进。

---

## 2. System Prompt 三层结构与核心行为准则（`agent/system_prompt.py` & `agent/prompt_builder.py`）

`agent/system_prompt.py` 将 `System Prompt` 按缓存友好度从最稳定到易变化分为三层，层间使用 `\n\n` 连接：

| 层级 | 包含内容 | 刷新频率与缓存特征 |
| --- | --- | --- |
| `stable`（稳定层） | `DEFAULT_AGENT_IDENTITY`（身份与精简回复规范）、各类行为指引宏（工具强制执行、任务完成验收、并行工具调用、模型专属执行纪律）、环境与平台提示（`PLATFORM_HINTS`） | 跨会话几乎不变，位于前缀最前方，最大化命中跨请求前缀缓存 |
| `context`（上下文层） | 工作区快照、调用方传入的 `system_message`、项目上下文文件（`SOUL.md`、`AGENTS.md`、`.hermes.md`、`.cursorrules`） | 随工作目录与项目变更，带读取超时保护与注入威胁扫描 |
| `volatile`（易变层） | Skills 索引、内置记忆快照（`MEMORY.md` + `USER.md`）、外部记忆供应商静态说明（`MemoryProvider.system_prompt_block()`）、对话起始时间行（`Conversation started:`，取会话血缘根节点时间戳保证压缩后字节稳定） | 随会话初始化或压缩重建刷新，放在 `System Prompt` 末尾，避免变动影响前面两层的缓存命中 |

### 2.1 项目上下文文件的安全加载机制

在读取工作区内的 `AGENTS.md`、`.hermes.md` 或用户目录的 `SOUL.md` 时，`agent/prompt_builder.py` 做了三层防御：
1. **防阻塞超时读取**：`_read_text_with_timeout()` 在守护线程中读盘，默认超时 5 秒（`_CONTEXT_FILE_READ_TIMEOUT_SECS = 5.0`），避免 iCloud Drive / NFS 等网络挂载目录冷读卡住整个启动流程。
2. **提示词注入扫描**：`_scan_context_content()` 对文件正文执行威胁扫描。对于随代码仓库检出的 `AGENTS.md` / `.cursorrules`，一旦命中注入规则立即拦截并替换为 `[BLOCKED: ...]`；对于用户自己维护的 `SOUL.md`（`user_authored=True`），仅记录警告仍允许加载，避免用户自己写的文档被误伤。
3. **长度截断策略**：当项目说明文件超过字符预算（例如 20,000 字符）时，保留头部 70% 与尾部 20%，中间折叠省略，兼顾开头的核心概述与末尾的补充规则。

### 2.2 Hermes 关键行为指引 Prompt 设计

从第 19、20 集视频与 `agent/prompt_builder.py` 可以提炼出 5 条非常值得复用的行为规则设计：
+ **行动优先（`TOOL_USE_ENFORCEMENT_GUIDANCE`）**：禁止模型只口头描述“我接下来会去创建某文件”而结束回合；只要宣布执行动作，必须在同一轮回复中直接发出对应的 `tool_calls`。
+ **真实产物收口（`TASK_COMPLETION_GUIDANCE`）**：用户要求构建、运行或验证时，交付结果必须有真实工具执行输出支撑；遇到依赖或网络失败必须如实汇报并尝试替代方案，禁止伪造输出。
+ **独立调用并行化（`PARALLEL_TOOL_CALL_GUIDANCE`）**：彼此无数据依赖的多次读取、检索或命令，必须在同一轮 assistant 回复里批量发出多个 `tool_calls`，由 Runtime 并发执行，省去多轮整段历史重发成本；仅在后一步依赖前一步结果时串行调用。
+ **模型执行纪律（`EXECUTION_GUIDANCE`）**：遵循“缺信息先查工具再问用户，禁止编造”、“意图明确时直接按默认方案行动，减少无效反问”、“交付前自检正确性、事实依据、格式与副作用”。
+ **双目标判官与后台审查（`Goal Continuation Judge` & `Background Review`）**：长任务支持用独立辅助模型判定当前进展属于 `done`、`wait`（需人工输入）还是 `continue`（继续推进），防止长程任务跑飞或过早中止；正常回合结束后可选触发 `memory` / `skill` 后台审查，同时单独用 `Title Generation` 提示词在首轮对话后异步生成 3 到 7 词的会话标题。

> **核心结论**：优秀的 Agent Prompt 架构由三部分构成：面向前缀缓存的三层分层组装、面向仓库污染的文件安全扫描，以及面向执行可靠性的行为纪律约束。

---

## 3. 上下文压缩机制与两阶段管线（`agent/context_engine.py` & `agent/context_compressor.py`）

对话轮次增加后，即使主模型号称支持超大窗口，不断膨胀的旧工具输出与历史对话既会成倍增加费用，也会稀释模型注意力并诱发幻觉。Hermes 将上下文治理抽象为 `ContextEngine(ABC)`，默认实现为 `ContextCompressor`。

```mermaid
flowchart TD
    Start["检查上下文 Token 占用"] --> Gate1{"是否达到工具剪枝阈值<br/>或 Prompt Cache 已过期?"}
    Gate1 -- "是" --> Prune["阶段一：零 LLM 成本工具剪枝<br/>prune_tool_results_only()"]
    Gate1 -- "否" --> Gate2{"是否达到完整压缩阈值<br/>threshold_tokens?"}
    Prune --> SaveOrig["先将截断前的完整原文归档至 cache/pruned/"]
    SaveOrig --> Stub["替换为单行摘要桩 + 归档路径指针"]
    Stub --> Gate2
    Gate2 -- "否" --> Keep["保持现有消息列表不变"]
    Gate2 -- "是" --> Split["阶段二：划分 Head / Middle / Tail<br/>对齐 Tool Call 成对边界，严禁从中间截断"]
    Split --> HasMid{"Middle 是否存在<br/>可压缩内容?"}
    HasMid -- "否" --> Keep
    HasMid -- "是" --> AuxLLM["调用低成本辅助模型生成结构化摘要<br/>已有旧摘要则增量合并更新"]
    AuxLLM --> CheckOk{"摘要生成是否成功<br/>非 length 截断、非拒答?"}
    CheckOk -- "是" --> Assemble["组装：Head + 带前后标记的摘要消息 + Tail<br/>重建 System Prompt"]
    CheckOk -- "鉴权 / 网络 / 配额错误" --> Abort["取消本次压缩，保持原消息不动并进入冷却"]
    CheckOk -- "其他可降级异常" --> Fallback["使用确定性本地兜底摘要替换 Middle"]
```

### 3.1 阶段一：零 LLM 成本的确定性工具输出剪枝（`agent/context_compressor_prune.py`）

在真正调用辅助模型做全文摘要之前，Hermes 先执行廉价且确定性的工具输出剪枝（`prune_tool_results_only()`），专门清理历史轮次里体积巨大的终端日志、文件内容与搜索结果：
+ **保护正在进行的当前轮次**：通过 `turn_start` 索引严格保护当前活跃回合的所有工具输出不被剪掉，防止模型还没读完就被截断而反复重跑带副作用的命令。
+ **先归档、再替换（零丢失）**：每一条被缩短的工具结果都会先把完整原文写入本地 `cache/pruned/` 目录，并把消息内容替换为一行紧凑摘要桩（例如 `terminal_stub` 保留命令、退出码、输出行数以及非零退出时的最后一行报错），桩内附带原文归档路径。如果归档写盘失败，该条结果保持原样不动。
+ **未读超长结果保留首尾摘录**：对于因超长必须在模型阅读前降级的工具输出，`unread_excerpt_stub()` 保留前 600 字符与后 600 字符，并提示模型分页读取，避免盲猜或重复执行命令。
+ **缓存感知触发**：当上游 Prompt Cache 已经过期（`cold_cache=True`）时，改写历史消息不会产生额外的缓存击穿代价，因此可以直接使用更积极的回收门槛（`_COLD_CACHE_MIN_RECLAIM_TOKENS = 16_000`）；缓存仍温热时则需跨过更高的最小收益门槛才会执行剪枝。

### 3.2 阶段二：Head / Middle / Tail 边界划分与增量结构化摘要

当真实计费的 `prompt_tokens` 超过阈值（默认窗口的 75% 附近，可配置）时，触发完整压缩：
1. **三段划分与边界对齐**：
   - **Head（头部保护区）**：保护 `System Prompt` 与开头若干条初始上下文消息（`protect_first_n`，默认 3 条非系统消息），锚定任务初衷。
   - **Tail（尾部保护区）**：按 **Token 预算**计算（源码中 `lean_tail_budget()` 按上下文窗口的 2.5% 计算并受下限 10K / 上限 25K 与触发阈值 50% 约束），从末尾向前保留最近对话，同时借助 `demote_stale_tail_tools()` 把尾部里超出最近 6 轮的陈旧大工具输出降级为恢复桩。
   - **Tool Call 成对完整性**：划分 Head / Middle / Tail 切点时，绝不把 `assistant(tool_calls)` 和紧随其后的 `role: "tool"` 结果从中间切断，防止发送给 OpenAI 兼容接口时触发协议校验报错。
2. **两套分离的 Prompt 协议**：
   - **辅助模型写摘要用的 Prompt**：明确要求采用低成本快速模型，禁止输出寒暄，严格沿用用户对话语言，**强制用 `[REDACTED]` 屏蔽一切 API Key、Token、密码和连接串**，已完成动作必须写成过去式事实，避免写成开放指令。
   - **主模型读摘要用的包装边界**：用 `SUMMARY_PREFIX`（声明“以下为仅供背景参考的历史压缩摘要，不要回答摘要里的旧问题，请以摘要后的新用户消息为准”）和 `SUMMARY_END_MARKER` 包裹摘要正文，避免主模型对旧上下文产生任务幻觉。
3. **固定结构化模板与迭代增量更新**：
   - 摘要不是一段自由发挥的短文，而是固定分节的结构化检查点（包含 `Goal`、约束与习惯、`Completed Actions`、当前活跃状态与关键决策、未决问题、`Relevant Files` 等），确保关键文件路径与已验证结论不因压缩而丢失。
   - 发生第 2 次及后续压缩时，进入增量模式：将上一份旧摘要（`previous_summary`）与本次新进入 Middle 的轮次一并交给辅助模型，在同一套结构骨架下合并更新。
4. **严格的结果验收与失败降级**：
   - **拒收截断与拒答**：如果辅助模型返回 `finish_reason == "length"`（摘要写到一半被输出上限截断）或返回安全拒答（`_is_refusal_response()`），绝不接受该半成品写入检查点，防止静默截断对话记忆。
   - **分级故障处理**：遇到鉴权失效、配额耗尽、网络不通或显式要求中止时，取消整次压缩保持原消息不动并进入冷却期（避免每轮反复重试失败的辅助路由）；遇到辅助路由卡顿超时时，支持通过 `ContextVar`（`_SUMMARY_ROUTE_PIN`）切换到备用模型重试一次，或在连续不健康时退化为确定性本地兜底摘要（`DETERMINISTIC_SUMMARY_ROUTE`）。
   - **Skill 剪枝安全提示**：如果历史中被剪掉过 `skill_view` 的返回正文，压缩后的检查点会注入 `SKILL_SAFETY_RULE`，明确要求模型在依赖该技能前先重新调用 `skill_view` 加载，禁止凭残缺记忆臆测技能步骤。

> **核心结论**：高质量的上下文压缩由“无损归档工具剪枝 + 保持工具调用成对的头尾切分 + 结构化增量检查点 + 截断/拒答拦截与降级兜底”四重机制共同支撑。

---

## 4. TypeScript（Fastify + OpenAI SDK）复刻设计映射

在全 TypeScript 后端中，可以把上下文构建与压缩独立为 `src/context/` 目录，完全解耦于 HTTP 路由与模型调用客户端：

### 4.1 目录结构建议

+ `src/context/prompt-builder.ts`：三层 `System Prompt`（`stable` / `context` / `volatile`）组装、项目上下文文件加载与安全扫描、会话级冻结缓存。
+ `src/context/token-budget.ts`：基于 `tiktoken` 或字符估算 + 上游返回 `usage.prompt_tokens` 的精确追踪器。
+ `src/context/tool-pruner.ts`：零 LLM 成本工具输出剪枝、归档原文到表或本地文件、保留当前轮次完整输出。
+ `src/context/compressor.ts`：`ContextCompressor` 类，实现 Head/Middle/Tail 边界对齐、辅助模型结构化增量摘要、截断/拒答校验与本地兜底。

### 4.2 核心 TypeScript 接口与数据结构

```ts
import type OpenAI from "openai";

export type ChatMessage = OpenAI.Chat.Completions.ChatCompletionMessageParam;

export interface SystemPromptTiers {
  stable: string;
  context: string;
  volatile: string;
}

export interface CompressionResult {
  messages: ChatMessage[];
  didCompress: boolean;
  beforeTokens: number;
  afterTokens: number;
  summaryText?: string;
  mode: "none" | "prune_only" | "llm_summary" | "deterministic_fallback";
}

export interface ContextEngine {
  updateUsage(usage: {
    promptTokens: number;
    completionTokens: number;
    cachedTokens?: number;
  }): void;
  pruneToolResults(
    messages: ChatMessage[],
    options: { turnStartIndex: number; coldCache: boolean }
  ): Promise<{ messages: ChatMessage[]; prunedCount: number }>;
  shouldCompress(currentPromptTokens?: number): boolean;
  compress(
    messages: ChatMessage[],
    options?: { force?: boolean; focusTopic?: string; memoryHints?: string }
  ): Promise<CompressionResult>;
}
```

### 4.3 切分边界对齐工具调用对的核心逻辑（TS 示例）

```ts
// 向左回退切分下标，保证绝不会把 assistant(tool_calls) 与其紧跟的 tool 结果切断
export function alignCutBoundary(messages: ChatMessage[], cutIndex: number): number {
  let idx = Math.max(0, Math.min(cutIndex, messages.length));
  while (idx > 0 && messages[idx]?.role === "tool") {
    idx -= 1;
  }
  // 如果刚好停在紧接 tool 消息前的 assistant(tool_calls) 上，整体纳入同一侧
  if (idx > 0 && idx < messages.length && messages[idx]?.role === "assistant") {
    const prevOrNextIsTool = messages[idx + 1]?.role === "tool";
    if (prevOrNextIsTool) {
      return idx;
    }
  }
  return idx;
}
```

前端 React 控制台可以在消息时间轴上直观渲染每一次“工具剪枝”与“上下文压缩检查点”事件节点（展示压缩前后 Token 数、压缩模式、可展开查看的结构化摘要正文），这也是面试展示 Agent 可观测性的极佳亮点。

> **核心结论**：TypeScript 复刻时把 `SystemPromptBuilder`、`ToolPruner` 与 `ContextCompressor` 独立成纯函数与状态清晰的模块，最容易写出高覆盖率单元测试并在前端可视化压缩过程。

---

## 5. 模块核心机制小结

| 机制/概念 | 解决的问题 | 一句话要点 |
| --- | --- | --- |
| 三层冻结 `System Prompt` | 每轮动态拼装导致 Prompt Prefix Cache 失效 | 按 `stable` / `context` / `volatile` 分层排序，会话内冻结，仅压缩后重建 |
| 上下文文件安全扫描与超时读 | 外部仓库文档携带提示词注入或网络盘卡住启动 | 守护线程限时读取，对仓库级说明文件拦截注入特征并按头尾比例截断 |
| 零 LLM 工具输出剪枝 | 历史冗长终端日志与文件读取迅速耗尽上下文预算 | 先归档原文再替换为单行摘要桩，保留当前活跃轮次完整输出 |
| Head / Middle / Tail 压缩 | 长对话触达窗口上限时既要省 Token 又不能丢主线 | 保护开头锚点与按 Token 预算划定的尾部，仅用辅助模型增量摘要中间段 |
| 截断/拒答校验与降级兜底 | 辅助模型输出截断、拒答或故障导致对话历史损坏 | 拒收 `finish_reason=length` 与拒答响应，区分致命错取消压缩与兜底摘要 |

---

## 6. 高频面试自测题（含答案）

1. **为什么 Hermes 坚持先做“工具输出剪枝”，再做“LLM 对话摘要压缩”？**

**答案：** 因为在真实 Agent 执行中，占用上下文体积最大的大多是历史工具返回的日志、网页或文件内容，这类内容用确定性规则就能瞬间释放大量 Token 且零模型调用费用。先将旧工具结果归档后替换为单行摘要桩，可以显著推迟高成本的 LLM 摘要触发时机，同时避免把数万字符的原始噪声喂给摘要模型导致摘要质量下降或超出辅助模型窗口。

2. **上下文压缩切分 Head、Middle、Tail 时，为什么尾部保护要按 Token 预算计算，并且必须对齐工具调用边界？**

**答案：** 按固定消息条数保护尾部极不稳定：如果最近 6 条消息里有两条超大工具输出，尾部就会独自撑爆阈值；如果全是短问答，保留 6 条又丢失了太多近期上下文，因此按上下文窗口比例与上下限约束计算 Token 预算更稳定。此外，OpenAI 协议要求每条 `role: "tool"` 消息必须严格紧跟在包含对应 `tool_call_id` 的 `assistant` 消息之后，如果压缩切点位于两者中间，发往模型的请求会直接报参数非法错误，因此必须对齐切分边界。

3. **如果上下文压缩期间辅助摘要模型返回了 `finish_reason="length"` 或网络超时，系统应该怎么处理？**

**答案：** `finish_reason="length"` 说明摘要因达到最大输出 Token 被强行截断，属于残缺半成品，绝不能直接替换原有消息列表，否则会永久丢失未写完的历史事实并在后续增量压缩中滚雪球放大。正确做法是直接拒收该结果，并依据错误类型分层处理：鉴权或配额错误应取消本次压缩、原样保留消息并进入冷却期避免反复报错；单次超时可切换到备用模型重试一次，连续失败再按配置降级为确定性本地兜底摘要。

4. **为什么在会话中途调用了 `memory` 工具写入磁盘后，Hermes 不立即刷新当前会话的 `System Prompt`？**

**答案：** 立即刷新 `System Prompt` 会改变请求前缀字节内容，直接导致上游模型服务商的 Prompt Prefix Cache 失效，使整段长历史在下一轮重新按全价计费并拉高首字延迟。由于模型刚刚在同一会话的工具返回中已经看到自己写入了什么内容，当前会话并不缺少这部分信息；保持 `System Prompt` 冻结直到下一次新会话启动或发生上下文压缩时统一重建，能在信息完整与缓存收益之间取得最佳平衡。

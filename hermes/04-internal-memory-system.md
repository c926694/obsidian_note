# Hermes Agent 内置 Memory 与长期记忆存储

> 核心主线：长期记忆保存在本地文件，system prompt 使用会话快照，历史消息超出窗口时生成检查点摘要。
>
> 本篇目标：说明记忆写到哪里、何时进入模型输入，以及压缩后如何继续当前任务。
>
> 课程来源：AI_Julie《hermes agent 源码》第 4 集 `BV1KFN96rE6B`、第 7 集 `BV1sKNd65EyS`、第 10 集 `BV1ahgC6TEYF`、第 11 集 `BV1LCgk6gEoy`。第 4 集使用重新转写的课程正文；第 10 集提取压缩的触发条件、会话边界与失败处理。
>
> 源码核对基准：NousResearch/hermes-agent 的 `d27f22d18161c2b0f9c4d2361206859060953740`。演示展示同一 turn 的主要路径，生产实现还包含 provider、持久化与配置分支。

## 1. 哪些信息值得写进长期记忆

用户希望在以后的会话继续用中文交流，Agent 同时发现一项长期有效的环境约定。用户习惯适合放进 `USER.md`，环境约定适合放进 `MEMORY.md`。两者默认位于 Hermes 配置目录下的 `memories/`，由 `tools/memory_tool.py` 定位，`tools/memory_tool_store.py` 的 `MemoryStore` 负责读写。默认容量分别是 `USER.md` 的 1375 字符和 `MEMORY.md` 的 2200 字符，限制针对字符，计入条目分隔符；持久化条目以 `\n§\n` 分隔。

第 7 集演示的接口使用 `add`、`replace`、`remove`。在本文核对的官方版本中，`MEMORY_SCHEMA` 接收 `target` 和 `operations`，操作为 `add`、`patch`、`remove`。用 `add` 新增条目，用 `patch` 将条目中精确匹配且只出现一次的 `old_text` 替换为 `content`，用 `remove` 根据匹配片段删除整条。遇到匹配歧义时，工具反馈错误。容量按整批编辑后的字符数检查，因此可以在同一批操作中整理过时条目并加入新内容。当前任务的过程放入会话历史，角色和表达方式可由 `SOUL.md` 提供，外部服务由 Memory Provider 机制管理。

> **核心结论**：本地记忆保留可跨会话复用的少量事实，编辑操作具有明确的目标和容量限制。

## 2. 一轮对话会写入哪些存储

常规持久会话在 turn 开始时保存输入，`agent/turn_finalizer.py` 的 `finalize_turn` 在收尾时保存消息与结果。第 4 集将长期文件的写入时机归纳为三种。模型可以在工具循环中主动调用 `memory`，也可以响应用户明确提出的记忆请求；收尾时 `_mirror_turn_to_memory` 同步外部 provider，并按条件启动后台审查；用户也可以直接编辑 Markdown 文件。长期文件是否更新取决于本轮有没有值得保存且可确认的信息，以及该操作是否获准提交。

查找过去的消息时，`tools/session_search_tool.py` 中的 `session_search` 可在 SQLite 会话记录中检索关键词。启用外部 Memory Provider 后，`MemoryManager.sync_all` 可将会话内容同步给 provider，`MemoryManager.prefetch_all` 可在后续 turn 获取相关材料。课程以 Mem0 为例介绍语义搜索。关键词搜索适合按准确名称或短语找回原始片段，语义搜索可以找到措辞不同但相关的内容。

> **核心结论**：会话历史保留原始消息，长期文件记录经过筛选的事实，外部同步取决于 provider 配置。

## 3. 文件更新后，模型为什么还看到旧值

工具刚提交记忆写入，下一次模型请求在提示词未重建时仍使用原有的记忆块。`MemoryStore.load_from_disk` 生成 `_system_prompt_snapshot`，`format_for_system_prompt` 提供这一视图。实际提交后，长期文件与当前可读写条目更新，模型可以从工具结果获知；返回 `staged: true` 的操作仍需审批。第 7 集的 notebook 演示内存条目与冻结视图的差异，验证持久化时可检查实际执行后的文件。

冻结使常规请求维持稳定的提示词前缀。是否命中缓存，还取决于 provider、请求方式和缓存策略。新会话可以从文件加载新的记忆快照。压缩若触发提示词重建，`agent/system_prompt.py` 的 `invalidate_system_prompt` 会清除已缓存的提示词并重新加载记忆；保留原提示词的压缩路径则可以继续使用原有前缀。

> **核心结论**：工具结果提供本次写入的即时反馈，会话快照控制哪些记忆进入稳定的请求前缀。

## 4. 历史如何从长消息列表变成检查点

历史接近模型上下文上限时，`agent/context_compressor.py` 的 `ContextCompressor` 先用估算值判断压力，再用 `update_from_response` 收到的真实 token 用量校准。压缩会考虑需要保护的开头、近期消息与工具事务边界。旧工具结果可以先整理，再按头部、中段、尾部组织消息。首条任务和最新请求应保留；工具调用与对应结果需要保持完整。

首次压缩会根据中段生成结构化检查点，后续压缩把旧检查点与新增的中段合并更新。课程演示重点包括历史任务状态、已完成动作、关键决定、文件路径与仍有参考价值的信息。摘要提示词要求去除问候和敏感凭据，并区分历史记录与当前指令；摘要前缀与结束标记为主模型划定范围。摘要模型与回答模型可以独立配置，主模型使用保留的消息和摘要回答最新请求。

```mermaid
flowchart TD
    A["读取 MEMORY.md 与 USER.md"] --> B["建立会话提示词快照"]
    B --> C["加入历史与当前请求"]
    C --> D{"是否需要压缩？"}
    D -->|否| H["发送主模型请求"]
    D -->|是| E["选择头部、中段、尾部"]
    E --> F["根据中段及旧摘要生成检查点"]
    F --> G["拼接头部、检查点与尾部"]
    G --> H
    H --> I{"调用记忆写入工具？"}
    I -->|是| J["更新长期文件并返回工具结果"]
    J --> H
    I -->|否| K["完成当前 turn"]
```

> **核心结论**：压缩从历史中提取继续工作所需的事实，同时保留最新用户请求和完整的工具事务。

## 5. 压缩失败与会话轮转怎么处理

触发压缩时，还要确认摘要模型有足够的上下文空间，而且历史中有可压缩的中段。课程跟踪了预检、压缩可行性、会话压缩锁和结果提交。上游 `agent/conversation_compression.py` 的 `compress_context` 协调压缩，`CompressionCommitFence` 协调提交与取消。发生会话轮转时，`recover_rotated_compression_session` 可以恢复已经提交的后续会话。排查时可结合旧 transcript、活动 session ID 与后续请求实际使用的消息。

摘要失败时，课程展示了保留原历史和生成确定性缩减结果两种处理路径。只有得到符合条件的结果后才替换活动上下文。对请求过长、认证、限额或网络问题，重点在于保留错误信号，避免连续触发同一次失败。排查日志时应连看估算与实际用量、保留范围、摘要是否生成，以及客户端下一次请求实际使用的消息。

> **核心结论**：先确认压缩有空间且可执行，再将通过检查的结果用于后续请求，并保留可定位失败的记录。

## 6. TypeScript（Fastify + OpenAI SDK）复刻设计映射

`memory-store.ts` 维护条目、字符限制和文件写入。JavaScript 的 `string.length` 计算 UTF-16 code unit；需要沿用 Python 的字符计算时，可对最终序列化文本使用 `Array.from(text).length`。会话模块保存已渲染的提示词快照，压缩模块调用独立配置的 OpenAI SDK 请求生成摘要。会话持久化记录活动视图与原始历史的关联，Fastify 路由传递取消信号。

```ts
import type { ChatCompletionMessageParam } from "openai/resources/chat/completions";

type MemoryTarget = "memory" | "user";
type MemoryOperation =
  | { action: "add"; content: string }
  | { action: "patch"; oldText: string; content: string }
  | { action: "remove"; oldText: string };

interface MemoryWrite {
  target: MemoryTarget;
  operations: MemoryOperation[];
}

interface MemoryStore {
  snapshot(): Promise<Readonly<Record<MemoryTarget, string>>>;
  apply(write: MemoryWrite): Promise<{ status: "applied" } | { status: "staged"; pendingId: string }>;
}

type CompressionResult =
  | { status: "unchanged" }
  | { status: "compacted"; messages: ChatCompletionMessageParam[]; checkpoint: string };
```

运行时根据工具执行结果追加反馈，按会话边界更新快照。压缩服务记录触发原因、前后消息数和估算 token 数；检查点的历史标识保留在存储元数据中，发给模型时由 provider 适配模块按照接口支持的消息格式表达。

> **核心结论**：长期文件、提示词快照和压缩后的活动历史具有各自的更新时机。

## 模块核心机制小结

| 机制 | 内容或作用 | 关键位置 |
| --- | --- | --- |
| 内置记忆文件 | 可跨会话复用的用户习惯、环境和项目事实 | `tools/memory_tool.py`、`tools/memory_tool_store.py` |
| 会话快照 | 固定本会话常规请求使用的记忆块 | `MemoryStore._system_prompt_snapshot` |
| 检查点摘要 | 把旧历史压缩成可供当前请求参考的内容 | `agent/context_compressor.py` |
| 外部记忆扩展 | 检索、同步和工具交互 | `agent/memory_provider.py`、`agent/memory_manager.py` |
| 会话记录 | 保存和查找历史消息 | `hermes_state.py`、`tools/session_search_tool.py` |

> **核心结论**：判断一条信息如何保留，先确定它是长期事实、当前会话消息还是历史检查点。

## 高频面试自测题（含答案）

1. **为什么限制 `MEMORY.md` 和 `USER.md` 的字符数？**  
   两份文件会形成固定的模型输入成本。明确限制也能促使 Agent 合并重复条目或替换过时的事实。

2. **写入成功后，当前模型如何知道新内容？**  
   当前 turn 可读取记忆工具的执行反馈。后续新会话重建提示词快照时会读取已更新的文件。

3. **连续两次压缩历史时，需要向摘要模型提供什么？**  
   首次压缩提供本次选中的中段。再次压缩加入已有检查点和新增中段，便于摘要保留旧决定并反映最新变化。

4. **为什么压缩要保护工具调用与结果的边界？**  
   请求和结果通过 ID 关联。截断其中一边会破坏消息序列，也可能导致 provider 拒绝请求。

> **核心结论**：记忆写入前检查其长期价值，压缩历史时验证最新意图和工具关系依然完整。

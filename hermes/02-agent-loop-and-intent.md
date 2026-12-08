# Hermes Agent 核心循环与意图识别

> 核心主线：模型从当前请求和工具定义判断下一步，Agent 循环负责执行工具、提交结果和控制退出。
>
> 本篇目标：沿一次多步搜索请求理解消息构造、工具分派、待办状态与调用预算。
>
> 课程来源：AI_Julie《hermes agent 源码》第 12 集 `BV1GZ3u6yE91`、第 13 集 `BV1sa3u6aE5U`、第 14 集 `BV1E83G6hEvw`。第 12 集使用重新转写的课程正文。
>
> 源码核对基准：NousResearch/hermes-agent 的 `d27f22d18161c2b0f9c4d2361206859060953740`。课程的简化演示与上游版本可能使用不同的调用次数和变量名。

## 1. 一条用户消息如何进入循环

用户发来一条需要搜索并汇总的问题。一次用户请求形成一个 *turn*，同一个 turn 里可以请求模型多次。循环开始前，Agent 恢复会话使用的 system prompt，或者根据当前配置构造它，再把历史、新的用户消息，以及本次请求允许使用的工具定义组织成模型输入。课程演示把消息流写入 Markdown，方便查看每次模型调用前增加了哪些消息。

上游 Agent 类 `AIAgent` 位于 `run_agent.py`。在 `agent/conversation_loop.py` 中，`run_conversation` 接收 `user_message`、可选的 `system_message`、`conversation_history` 与 `task_id`；`_run_conversation_turn` 调用 `agent/turn_context.py` 的 `build_turn_context` 准备本轮数据，期间由 `_restore_or_build_system_prompt` 恢复或构造 system prompt。记忆块可以成为 system prompt 的一部分，发送之前也可触发上下文压缩。第 12 集的演示入口 `run_agent_loop.py` 使用兼容 Chat Completions 的 DeepSeek 客户端，并从本地读取历史和记忆。

> **核心结论**：一个 turn 表示一次用户请求，循环迭代表示同一请求内的多次模型交互。

## 2. 模型如何表达它对意图的判断

用户要求查资料、核对结果并用中文回答。模型同时看到语言要求、当前问题、历史与 `todo`、`web_search` 等工具 schema。第 12 集的工具指引要求先建立简短计划、最多搜索两次，随后用 `merge` 更新待办并依据搜索结果回答。指引描述工具的使用顺序与搜索目标，schema 描述可提交的参数；需要强制限制搜索次数时，由运行时按实际调用计数。模型可以先返回 `todo` 调用把工作表示为多项待办，再根据执行结果调用搜索工具，随后更新待办状态并输出答案。这个过程体现 ReAct 的动作与观察循环。「意图识别」可从模型选择的动作、参数和最终回复观察，待办与工具选择也会随新获得的信息更新。

模型回复经过标准化后，主循环根据 `assistant_message.tool_calls` 进入 `run_tool_round` 或 `finish_text_response`。以 Chat Completions 的消息表示为例，先保存包含 `tool_calls` 的 assistant 消息，再将每条 tool 消息的 `tool_call_id` 指向对应调用的 ID。这样下一次模型请求可以看到工具参数、执行结果与此前的决定。

```mermaid
flowchart TD
    U["收到用户请求"] --> C["恢复会话并组织消息与工具定义"]
    C --> B{"常规预算可用？"}
    B -->|可用| M["请求模型"]
    B -->|耗尽| G["按策略请求收尾或返回退出结果"]
    M --> T{"包含工具调用？"}
    T -->|是| R["分派工具并追加关联结果"]
    R --> B
    T -->|否| F["处理最终回复并结束 turn"]
    G --> F
```

> **核心结论**：工具调用将模型的判断转换成可校验、可执行、可追踪的结构化动作。

## 3. 工具定义与工具执行为何分开

将工具暴露给模型，需要工具名、用途和参数 schema。工具是否可用还取决于当前启用的 toolset 及相关检查。`tools/registry.py` 的 `ToolRegistry.register`、`get_definitions` 和 `dispatch` 分别负责登记、生成定义与通用分派。课程按顺序演示工具调用；上游 `agent/tool_executor.py` 同时提供串行、并发与分段执行路径。

课程调用名为 `todo`。上游 `tools/todo_tool.py` 注册的名称为 `todo_list`，并保留 `todo` 供旧记录回放。`agent/inline_tool_executors.py` 在执行时将 Agent 自己的 `_todo_store` 传给 `todo_tool`。`TodoStore` 支持读取列表和全量替换，`merge: true` 按任务 ID 更新。任务状态包括 `pending`、`in_progress`、`completed` 和 `cancelled`。搜索结果回写消息后，模型可根据证据更新这些状态。

> **核心结论**：schema 描述模型能发起什么调用，执行分派决定实际运行哪个 handler，以及使用哪份状态。

## 4. 模型多跑一次意味着什么

课程将常规预算设为 6，随后通过第 7 次请求尝试收尾。上游 `agent/iteration_budget.py` 的 `IterationBudget` 提供 `consume`、`refund`、`used` 和 `remaining`。常规循环同时要求 `api_call_count < max_iterations` 和 `iteration_budget.remaining > 0`。`agent/turn_iteration_prep.py` 的 `begin_iteration` 会增加 `api_call_count`；如果本次由 `_budget_grace_call` 放行，就消耗标记，常规预算扣减适用于普通迭代。API 重试发生在该迭代内，统计实际 provider 请求数时需计入这些尝试。

预算收尾请求停用工具，要求模型用已有证据作答。迭代次数与 token 用量各自计量，前者限制循环步数，后者反映模型实际消耗。常规结束、用户从客户端取消、请求失败和预算用尽都进入相应的退出路径。运行时还会按错误类别处理重试、上下文压缩或 provider 切换。

> **核心结论**：明确每个计数的含义，并在 trace 中记录收尾调用与退出原因，才能解释预算数字与调用记录的差异。

## 5. TypeScript（Fastify + OpenAI SDK）复刻设计映射

用户发起会话请求时，Fastify 路由校验输入并传递取消信号。会话模块恢复历史、system prompt 和待办状态；循环模块调用 OpenAI SDK，工具模块提供 schema 并执行 handler。采用 Chat Completions 时，直接使用 SDK 定义的消息和工具类型。通过流式接口输出内容时，按工具调用下标聚合参数分块，等待完整载荷后再校验和执行。

```ts
import type {
  ChatCompletionMessageParam,
  ChatCompletionTool,
} from "openai/resources/chat/completions";

interface TurnInput {
  sessionId: string;
  userText: string;
  maxIterations: number;
  signal: AbortSignal;
}

interface ToolContext {
  sessionId: string;
  signal: AbortSignal;
}

interface ToolEntry {
  schema: ChatCompletionTool;
  // 校验工具参数后执行，返回可写入工具消息的内容。
  execute(rawArguments: string, context: ToolContext): Promise<string>;
}

type TurnResult =
  | { reason: "completed"; text: string; messages: ChatCompletionMessageParam[] }
  | { reason: "budget_exhausted" | "cancelled" | "failed"; messages: ChatCompletionMessageParam[] };
```

`agent-loop.ts` 管理预算和退出；`tool-registry.ts` 根据启用规则解析工具集合并分派；`todo-store.ts` 按会话保存待办；`session-store.ts` 保存消息。对外响应使用有限的退出原因；内部记录请求序号、工具名、调用 ID、执行时间和错误类型，供离线评估关联。

> **核心结论**：用 SDK 类型保存消息协议，让工具状态、循环预算与 HTTP 生命周期由各自的模块管理。

## 模块核心机制小结

| 机制 | 处理的问题 | 关键位置 |
| --- | --- | --- |
| Turn 与循环 | 在一个用户请求中推进多步任务 | `agent/conversation_loop.py` |
| 工具调用与结果 | 将模型动作与执行结果配对 | assistant 的 `tool_calls` 与 tool 的 `tool_call_id` |
| 工具登记和待办 | 暴露可用工具，保存任务进度 | `tools/registry.py`、`tools/todo_tool.py` |
| 调用预算与收尾 | 控制模型调用并解释退出原因 | `agent/iteration_budget.py`、`_budget_grace_call` |

> **核心结论**：输入、动作、观察结果与退出原因共同描述了一次 turn 的完整过程。

## 高频面试自测题（含答案）

1. **为什么一个 turn 可能请求模型多次？**  
   用户的一次请求可以包含多个需要外部信息的步骤。Agent 执行工具并提交结果后，模型才能决定下一步或给出答案。

2. **为什么 todo 要同时出现在模型工具定义与运行时工具分派中？**  
   schema 让模型知道参数格式。执行路径需要访问当前会话的 `TodoStore`，保证待办更新被后续迭代看见。

3. **常规预算为 6 时，如何判断第 7 次调用是否异常？**  
   核对调用是否被标记为收尾，以及预算耗尽时允许的转移路径。结合工具是否停用、最终答案是否产生和退出原因判断。

4. **为什么要保留带 `tool_calls` 的 assistant 消息？**  
   后续模型请求需要理解工具结果对应哪次调用。仅保留工具输出会丢失调用 ID、工具名称和调用参数的关联。

> **核心结论**：根据模型请求、工具消息与预算记录，可以复现一轮会话的决策顺序。

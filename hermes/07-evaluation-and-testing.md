# Hermes Agent 评估体系与单元测试设计

> 核心主线：运行时记录一次 Agent 执行的证据，离线评估读取证据，单元测试检查独立机制。
>
> 本篇目标：根据同一条任务的消息、工具、预算和退出记录定位问题，并为缓存、压缩和记忆扩展设计可重复的检查。
>
> 课程来源：AI_Julie《hermes agent 源码》第 15 集 `BV1ta316ME39`、第 16 集 `BV11R3y6YE4y`、第 17 集 `BV1FC3n69Ebq`。
>
> 源码核对基准：NousResearch/hermes-agent 的 `d27f22d18161c2b0f9c4d2361206859060953740`。第 16 集的 evaluator、样例和运行脚本属于课程演示，上游测试以仓库实际文件为准。

## 1. 一次 Agent 执行需要留下什么证据

用户要求查资料时，返回的文字可能正确，但过程可能绕远、重复调用或提前退出。评估需要看到输入如何构造、模型何时决定使用工具、工具执行返回什么、循环为何退出。课程建议结合日志和结构化 trace。日志提供异常和环境诊断；trace 记录可用于检查的事件流，按 session ID、turn ID、请求序号和工具调用 ID 关联。

上游 `agent/turn_finalizer.py` 的 `_log_turn_exit` 将退出原因写入 `agent.log`。设计离线评估的结构化事件时，每次请求可记录 provider、模型、system prompt 指纹、工具集合及用量；每次工具调用可记录工具名称、调用 ID、耗时和结果类别。结束事件保留最终回复状态、预算使用和退出原因。评估端按相同任务集与配置比较成功率、模型请求次数、工具错误率与耗时。

> **核心结论**：最终文本说明交付了什么，结构化执行证据说明结果如何产生，以及额外消耗发生在哪一步。

## 2. 离线评分如何重放一次执行

第 16 集的演示使用已经采集的 Agent Loop 日志。第一层用 pytest 检查运行记录应满足的关系，第二层按案例预期离线评分。案例可以指定需要出现的工具、禁止出现的工具、最大步数、是否允许收尾，以及是否需要最终回复。正常案例的工具序列包含 `todo → web_search → todo → todo`。异常案例缺少 user 消息，并出现该案例禁止的 `execute_code`。因此即使文本看起来完整，也能从记录发现输入与工具选择存在问题。

检查消息时应结合请求协议和场景。连续用户消息可能来自历史或客户端行为；工具消息应该对应前面合法的 assistant 工具调用。检查 system prompt 指纹与工具名列表时，要限定在课程所述的同一稳定区段内，压缩、配置变更或 provider 特有转换可以形成新边界。收尾请求单独计数，并检查其退出状态是否与实际交付一致。报告应记录触发失败的事件、预期与实际值，使开发者能找到对应路径。

对于工具顺序、次数和错误码，可用确定性规则重复评分。对回答覆盖程度、信息质量一类语义问题，可增加 LLM-as-a-judge，并记录评分提示词、评分模型与版本。离线评分只读取已保存的 run；调整运行逻辑后，应重新采集执行记录，再比较同一案例的评分。

上游 `evals/compaction/runner.py` 提供另一项可核验的评估。它以长会话记录为输入，为将被压缩的区域生成事实问题，比较各策略压缩后回答的准确度与保留的 token 数。`evals/compaction/report.py` 生成报告。运行这一评估需要配置模型 provider，因为答案生成和裁判都调用模型。

```mermaid
flowchart TD
    A["运行指定任务"] --> B["保存消息、工具、预算及退出事件"]
    B --> C["读取事件与案例预期"]
    C --> D["检查运行不变量"]
    C --> E["按案例规则离线评分"]
    D --> F["记录失败事件和原因"]
    E --> F
    F --> G["生成报告并比较同一任务的结果"]
```

> **核心结论**：保留执行记录后可以重复评分，规则检查和语义评分各自提供对应的证据。

## 3. 哪些断言应该长期成立

模型更换版本后，答案措辞、搜索次数和工具顺序可能改变。课程将检查分为行为不变量和变更检测。行为不变量描述数据之间必须成立的关系，例如工具结果有可对应的调用、退出原因与预算状态一致、当前用户请求仍然存在。变更检测可以固定标准样例的指定字段，在有意调整行为时审查并更新基准。涉及确定性规则的检查可直接调用真实实现，涉及模型表现的比较使用真实执行产生的 trace。

上游可从 `tests/agent/test_iteration_budget_warning.py` 与 `tests/agent/test_prompt_cache_prefix_contract.py` 查看如何约束局部行为。课程演示中的同一份坏样例可以同时暴露多项违规；报告应保留独立检查项，让人区分根因和伴随现象。

> **核心结论**：对运行规则断言稳定的关系，对可变行为使用明确维护的基准。

## 4. 缓存与上下文压缩应该怎么测

课程用「system 加末尾三条可标记消息」讲解 Anthropic 缓存断点。上游 `agent/prompt_caching.py` 的 `build_prompt_cache_plan` 按请求目标选择布局。在消息标记路径上，`apply_anthropic_cache_control` 可以为匹配的静态 system 前缀和完整 system prompt 各打一个断点，再把剩余断点交给可标记的近期消息。原生 Anthropic 的工具缓存布局也可以把断点分配给工具数组。对应测试见 `tests/agent/test_prompt_caching.py` 与 `tests/agent/test_anthropic_prompt_cache_policy.py`，可检查 marker 上限、可标记消息、重复规划和原始消息是否保持原样。缓存命中可从实际请求用量查看。

压缩测试覆盖触发判定与输出结构。用真实的 provider usage 校准估算值，验证接近阈值时的行为；构造带完整工具事务的长历史，断言头部、最新请求、工具调用及结果在重组后仍能对应，摘要内容带有历史说明。对摘要失败的路径，检查运行时产生的错误状态、是否进入冷却，以及原上下文是否按实际策略保留。上游入口为 `ContextCompressor.should_compress`、`update_from_response` 和 `compress`，可查看 `tests/agent/test_context_compressor.py` 等测试。

> **核心结论**：缓存测试检查请求格式和前缀，压缩测试检查触发条件、消息完整性及失败行为。

## 5. 如何测试外部 Memory Provider

启用外部记忆后，生命周期跨越初始化、turn 开始前检索、工具执行、turn 结束后同步，以及会话结束。课程检查内置插件与用户安装插件是否都能被发现，provider 初始化能否收到正确的 session ID，工具 schema 是否遵守平台允许的 toolset，工具名是否交给对应 provider，以及写入本地记忆时通知是否传到外部 provider。

检索返回的内容要用明确的记忆上下文边界提供给模型。`agent/turn_context.py` 中的 `compose_multimodal_context_part` 会调用 `build_memory_context_block`，可检查边界标识与原用户输入是否各自保留。接口与管理类分别见 `agent/memory_provider.py` 的 `MemoryProvider`、`agent/memory_manager.py` 的 `MemoryManager`。相应测试见 `tests/agent/test_memory_provider.py` 和 `tests/agent/test_memory_provider_init.py`。

> **核心结论**：沿 provider 生命周期验证发现、检索、工具路由、同步和通知，才能发现只在接入外部记忆后出现的问题。

## 6. TypeScript（Fastify + OpenAI SDK）复刻设计映射

Fastify 接入层生成 turn ID；`agent-loop.ts` 和工具模块发布结构化事件；OpenAI SDK 适配层提取 usage、模型和请求 ID。离线入口 `eval-runner.ts` 读取已录制的 JSONL 与案例预期，通过 `scorers.ts` 输出检查结果。测试直接调用预算、消息和压缩输出校验等代码，模型表现由真实运行记录评估。

```ts
type ExitReason = "completed" | "budget_exhausted" | "cancelled" | "failed";

type TraceEvent = { turnId: string; sequence: number } & (
  | { kind: "model_request"; systemFingerprint: string; toolNames: string[]; grace: boolean }
  | { kind: "tool_result"; callId: string; toolName: string; ok: boolean; durationMs: number }
  | { kind: "turn_finished"; reason: ExitReason; hasFinalText: boolean }
);

interface EvalCase {
  id: string;
  requiredTools: string[];
  forbiddenTools: string[];
  maxRegularRequests: number;
  allowGrace: boolean;
}

interface CheckResult {
  name: string;
  passed: boolean;
  evidenceSequence?: number;
  detail: string;
}
```

工具调用和消息结构可作为其他事件扩展，评分前只校验一次 trace 与案例输入。记录 system prompt 指纹时，对稳定的序列化结果计算摘要。报告保留案例 ID、规则版本和失败事件序号；因此同一条 trace 可以在规则更新后重新评分。

> **核心结论**：以带版本的事件格式连接运行时和评估器，用可定位的事件记录支撑每条失败判定。

## 模块核心机制小结

| 检查 | 主要输入 | 输出 |
| --- | --- | --- |
| 离线评估 | 执行 trace 与案例预期 | 检查结果、评分、失败证据 |
| 行为不变量 | 消息、调用 ID、预算和退出状态 | 可重复判定的运行规则 |
| 缓存与压缩测试 | 请求消息、缓存策略、token 用量与压缩结果 | 请求格式和会话连续性 |
| Provider 回归测试 | 插件配置、会话身份、检索和工具事件 | 生命周期与路由检查 |

> **核心结论**：按需要验证的行为选择输入和证据，报告才足以帮助定位问题。

## 高频面试自测题（含答案）

1. **离线评估为什么可以不请求模型？**  
   工具调用、消息角色、预算与退出原因已经记录在 trace 中。确定性评分只需读取这些字段；语义评分需要独立配置评审模型。

2. **怎样判断消息顺序测试是否合理？**  
   根据 provider 的消息规则检查调用与结果的对应关系，并测试系统支持的真实历史形态。简单要求 user 与 assistant 逐条交替会把有工具消息的合法对话判成失败。

3. **如何验证压缩仍能接续当前任务？**  
   检查最新用户请求、必要的工具调用与结果均被保留，且中段摘要明确标记为历史参考。真实执行还可比较压缩前后的任务完成率。

4. **如何检测外部记忆工具的路由错误？**  
   创建具有明确名称和工具 schema 的已安装 provider，通过实际管理入口完成发现与初始化，再检查指定工具调用与写入通知是否到达对应 provider。

> **核心结论**：先说明待验证的运行规则，再选择能直接证明该规则成立的输入与输出。

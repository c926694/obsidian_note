# Hermes Agent 全景架构、四层记忆与无框架自研设计

> **核心主线**：Hermes Agent 直接基于 OpenAI 协议构建平台无关的核心运行时（Runtime），围绕“冻结前缀保缓存、四层记忆分治、工具与执行环境解耦、可插拔扩展与离线评估体系”搭建生产级 Agent 架构。  
> **本篇目标**：建立 Hermes Agent 的全局目录与分层架构认知，理解自研 Agent Loop 与编排框架的取舍边界，并形成一套面向全 TypeScript（Fastify + OpenAI SDK + React）的完整项目蓝图。  
> **涵盖视频**：`BV14BN96yEdh`（01 架构概览）、`BV1MbKG6aEJx`（05 架构与四层记忆精讲）、`BV1WDNd65ELh`（06 啃源码路线）、`BV15bM96aE4E`（12.1 为什么不用 LangChain / LangGraph）、`BV1HiMR61EAU`（13 架构最终篇）。  
> **对照源码**：`run_agent.py`、`agent/conversation_loop.py`、`agent/system_prompt.py`、`agent/memory_manager.py`、`agent/context_engine.py`、`tools/registry.py`、`hermes_state.py`。

---

## 1. 全景分层架构与核心不变量

阅读完整 30 集课程与 `NousResearch/hermes-agent` 官方仓库源码后，可以把 Hermes Agent 归纳为四个职责边界清晰的层次：接入层（I/O Surfaces）、核心运行时（Agent Core / Runtime）、持久化与记忆层（Persistence & Memory）、能力与插件边缘层（Capabilities & Edge）。

```mermaid
flowchart TD
    subgraph Surfaces["接入层 (I/O Surfaces)"]
        CLI["CLI / TUI / Desktop"]
        GW["Message Gateway (多聊天平台)"]
        API["HTTP / SSE API Server"]
        CRON["Cron Scheduler Ticker"]
    end

    subgraph Runtime["核心运行时 (Agent Core / Runtime)"]
        Loop["AIAgent & ConversationLoop<br/>多轮推理 + 预算控制 + 打断与重试兜底"]
        SP["SystemPromptBuilder<br/>stable / context / volatile 三层冻结"]
        CE["ContextEngine / ContextCompressor<br/>零 LLM 工具剪枝 + 增量结构化摘要"]
        Reg["ToolRegistry & Inline Executors<br/>Schema 分发 + 串并发执行"]
    end

    subgraph Memory["四层记忆与持久化层"]
        L1["Layer 1: MEMORY.md / USER.md<br/>高信噪比常驻快照 (字符上限约束)"]
        L2["Layer 2: SQLite state.db<br/>会话原文归档 + session_search 全文检索"]
        L3["Layer 3: External MemoryProvider<br/>Mem0 / 向量库 (单插件语义召回与异步同步)"]
        L4["Layer 4: Skills & Knowledge<br/>可复用操作流程沉淀与按需加载"]
    end

    subgraph Edge["能力与隔离边缘层"]
        Env["Execution Environments<br/>Local / Docker / SSH / 云端沙箱"]
        Eval["Evaluation & Trace<br/>结构化事件日志 + 离线评分 + 单元测试"]
    end

    Surfaces --> Loop
    Loop --> SP
    Loop --> CE
    Loop --> Reg
    SP --> L1
    Loop --> L2
    Loop --> L3
    Reg --> L4
    Reg --> Env
    Loop -.-> Eval
```

### 1.1 运行期目录结构（`~/.hermes/`）

理解一个 Agent 系统最直观的方式是查看它在磁盘上持久化了什么文件：
+ `config.yaml`：模型路由、记忆字符上限（`memory_char_limit: 2200`、`user_char_limit: 1375`）、压缩阈值、终端环境与外部记忆供应商配置。
+ `.env` / `auth.json`：模型服务商密钥与鉴权凭据。
+ `SOUL.md`：用户手写的人格设定与沟通基调（不参与每轮自动改写）。
+ `memories/MEMORY.md` 与 `memories/USER.md`：由 Agent 主导维护的长期事实库与用户档案，条目间以 `\n§\n` 分隔。
+ `state.db`：SQLite 会话数据库，保存所有会话完整原文供 `session_search` 全文检索与历史回溯。
+ `skills/`、`cron/`、`sessions/`、`logs/`：分别保存沉淀的技能文档、定时任务与执行日志、网关会话状态和运行日志。

### 1.2 五条核心架构不变量

Hermes 在长达数万行演进中始终守住五条工程不变量：
1. **System Prompt 会话级冻结**：启动时读取三层内容组装一次并缓存，会话中途即便更新了磁盘上的 `MEMORY.md` / `USER.md`，也不改写当前会话的 `System Prompt`，只在压缩事件或新会话启动时重建，最大程度保护上游 Prompt Prefix Cache。
2. **禁止中途随意切换 Toolset**：工具定义同样属于请求前缀的一部分，会话中途频繁增删工具列表会直接破坏前缀缓存。
3. **Core 平台无关**：无论消息来自网页、CLI、聊天网关还是定时任务，核心循环只接收标准化的 `user_message`、`history` 和 `session_id`，不耦合具体前端或渠道细节。
4. **Profile 严格隔离**：每个配置档案拥有独立的目录与密钥作用域，后台线程必须显式透传上下文，防止多会话交叉污染。
5. **可观测与可随时打断**：每一次模型请求、工具调用、预算消耗和退出原因都进入结构化轨迹，并且任意时刻收到用户取消信号都能安全收口，防止失控循环。

> **核心结论**：生产级 Agent 的核心竞争力在于对前缀缓存、状态边界、异常兜底与可观测性的精细治理。

---

## 2. 四层记忆与技能分治模型

第 5 集课程重点梳理了 Hermes 将记忆划分为四层的设计思路，明确回答了“一条信息究竟该存哪里”的问题：

| 层级 | 载体 | 检索方式 | 适用内容 | 维护方式 |
| --- | --- | --- | --- | --- |
| Layer 1 | `MEMORY.md` + `USER.md` | 每轮启动快照全量注入 | 长期不变的用户习惯、关键环境约束、避免重复纠正的高价值事实 | 严格字符上限（2200 / 1375），写前扫描防提示词注入，支持 `add`/`patch`/`remove` |
| Layer 2 | SQLite `state.db` | `session_search` 全文关键词检索 + 辅助模型摘要 | 所有历史会话原始记录、上周讨论过的具体报错或编号 | 每轮自动持久化原文，按需检索回溯，不挤占常驻上下文 |
| Layer 3 | External `MemoryProvider`（如 Mem0） | 向量语义检索（Top-K）+ 轮后预热缓存 | 跨月跨会话的模糊语义记忆、大项目实体事实 | 轮后由 LLM 抽取离散事实（新增/更新/删除冲突条目），异步串行写入并经熔断与脱敏保护 |
| Layer 4 | `skills/` 技能库 | 索引常驻 + 按需 `skill_view` 加载 | 复杂多步工作流（5 步以上工具链）、疑难故障排查经验 | 解决复杂问题后沉淀为可复用操作流程，发现过期立即 `patch` 修补 |

记忆与技能的界线非常清晰：**Memory 记录“知道什么（声明式事实）”**，**Skill 记录“怎么做（过程式步骤）”**；一周后即过时的任务进度和临时待办既不进 Layer 1 也不进 Layer 4，只留在 Layer 2 的历史原文里按需搜索。

> **核心结论**：用字符上限倒逼 Layer 1 保持高信噪比，用原文检索兜底细节，用语义向量扩展长程记忆，用技能文件沉淀操作流程。

---

## 3. 运行时主状态机与异常兜底

第 30 集最终篇将整套 Runtime 归纳为一个公式：**一次 Turn = 构建上下文 + N 次（模型推理 → 工具执行 → 观察回写）循环 + 一次 Finalize 收尾**。在真实的生产环境中，决定 Agent 能否上线的关键在于主循环的“防失控刹车”与“故障兜底路径”：

+ **三道防循环刹车**：
  1. **常规迭代上限（`max_iterations` + `IterationBudget`）**：精确计数并支持失败退款，防止无限循环耗光预算。
  2. **预算收尾宽限调用（`_budget_grace_call`）**：常规步数耗尽时停用工具，额外发起一次纯文本收尾请求，让模型基于已有证据给出体面总结，避免直接报错中断用户体验。
  3. **显式中断信号（Interrupt / Abort）**：用户点击停止或断开连接时立即终止循环，且跳过本次外部记忆写入，避免半成品污染长期记忆。
+ **循环内错误分级处理**：模型调用遇到瞬时限流或网络抖动走退避重试；遇到上下文超长错误触发紧急压缩后重试；遇到主模型不可用切换备用路由；遇到不可恢复鉴权错误则记录退出原因并干净退出。
+ **统一协议适配**：Hermes 底层兼容 OpenAI Chat Completions、Codex Responses 与 Anthropic Messages 三种接口，但在自研项目中直接围绕 OpenAI SDK 标准协议设计即可平滑对接 DeepSeek、OpenAI、Qwen 等主流模型。

> **核心结论**：把迭代预算、宽限收尾、取消信号与重试降级做成主循环的一等公民，是从玩具 Demo 迈向工程级 Agent 的分水岭。

---

## 4. 为什么 Hermes 没有使用 LangChain / LangGraph

第 29 集针对面试高频问题做了深度分析：以 Hermes、Cursor、Claude Code 为代表的严肃 Agent 产品，几乎全部选择直接基于模型官方 SDK 自研核心循环，没有引入 LangChain / LangGraph 作为编排中间件。

| 维度 | LangChain / LangGraph 路线 | Hermes 自研路线（原生 SDK + 自研 Loop） |
| --- | --- | --- |
| 适用阶段 | 快速验证原型（POC）、黑客松、标准知识库 Demo、强分支审批工作流 | 需要精细控制成本、长会话缓存、多渠道接入、深度定制的长期产品 |
| 抽象与可控性 | 抽象层较厚，版本与接口变动频繁，深度定制缓存或压缩时常需绕过框架 | 核心循环代码透明可控，可直接按字节控制 Prefix Cache、工具剪枝与并发策略 |
| 调试与观测 | 依赖框架生态（如 LangSmith）排查黑盒链路 | 自主输出结构化 Trace 事件，直接与离线评分器和单元测试打通 |
| 工程能力映射 | `Chain` / `StateGraph` / `ToolNode` / `Checkpointer` / `HITL` | `run_conversation` 循环 / `ToolRegistry` / `state.db` + `ContextCompressor` / 审批拦截器 |

面试官询问“是否用过 LangChain / LangGraph”，本质是在考察你是否理解 `LLM → Tool → Observation` 循环、状态持久化、上下文压缩、人机协同审批（HITL）与可观测性等核心概念。掌握自研 Runtime 后，反过来理解框架只是对照映射几组抽象名词而已。

> **核心结论**：直接基于 OpenAI SDK 编写清晰可控的 Agent Runtime，既避免框架黑盒束缚，又能在简历和面试中充分展现对底层工程机制的掌控力。

---

## 5. 面向全 TypeScript（Fastify + OpenAI SDK + React）的项目蓝图

结合这 30 集课程与官方源码的精华，你的全 TypeScript 类 Hermes Agent 项目可以采用单体仓库（Monorepo）结构，砍掉多聊天平台 Gateway 等非核心外围负担，把全部精力聚焦在面试含金量最高的 **Runtime、Memory、Context、Tools/Env、Cron、Evaluation 与可视化控制台** 七大能力上：

+ **后端目录（`backend/src/`，Fastify + TypeScript + OpenAI SDK）**：
  + `core/agent-loop.ts`：主循环、`IterationBudget`、宽限收尾、`AbortSignal` 打断。
  + `core/model-client.ts`：OpenAI SDK 封装、流式聚合、退避重试与备用路由。
  + `core/trace-recorder.ts`：结构化 JSONL / 数据库 Trace 事件记录器。
  + `context/prompt-builder.ts`：`stable` / `context` / `volatile` 三层组装与会话级冻结。
  + `context/tool-pruner.ts`：零 LLM 工具输出剪枝与原文归档。
  + `context/compressor.ts`：Head / Middle / Tail 边界对齐与增量结构化摘要。
  + `memory/memory-store.ts`：内置记忆存储（字符上限、`add`/`patch`/`remove`、注入扫描）。
  + `memory/memory-provider.ts`：`MemoryProvider` 接口定义。
  + `memory/memory-manager.ts`：单外部供应商编排、串行异步队列、熔断门控、出口脱敏。
  + `memory/scrubber.ts`：流式 `<memory-context>` 围栏清洗器。
  + `memory/providers/`：PostgreSQL `pgvector` 或 Mem0 外部记忆供应商实现。
  + `tools/registry.ts`：`ToolRegistry` 注册、Schema 生成、参数校验与并发分发。
  + `tools/todo-store.ts`：会话级待办列表工具（`todo_list`）。
  + `tools/session-search.ts`：历史会话全文检索工具。
  + `tools/env/`：`ExecutionEnvironment` 抽象（Local / Docker 沙箱）。
  + `cron/scheduler.ts`：数据库原子抢占 Ticker、At-Most-Once 调度与安全扫描。
  + `cron/cron-tool.ts`：单工具动作压缩（`cronjob_manage`）。
  + `eval/runner.ts`、`eval/scorers.ts`、`eval/compaction-eval.ts`：离线 Trace 回放、确定性规则与语义评分、上下文压缩保真度基准测试。
  + `routes/`：Fastify REST 与 SSE 路由（会话、记忆、定时任务、评测）。
+ **前端目录（`frontend/src/`，React + TypeScript + Vite）**：
  + `pages/ChatWorkspace.tsx`：流式对话、思考与工具调用卡片、压缩检查点时间轴。
  + `pages/MemoryCenter.tsx`：内置记忆编辑、快照视图、外部向量记忆检索与审计。
  + `pages/CronManager.tsx`：定时任务管理与历史运行日志。
  + `pages/EvalDashboard.tsx`：评测集运行、规则与语义得分对比、Trace 逐帧回放。

### 5.1 后端与前端的联动亮点

+ **后端工程亮点**：利用 Fastify 的强类型 Schema 校验与低开销流式推送，把“冻结前缀缓存统计（展示 `cached_tokens` 命中率）”、“零 LLM 工具剪枝 + 增量摘要”、“单外部供应商熔断与流式围栏清洗”、“数据库原子抢占定时调度”和“离线 Trace 评测回归”做成可量化、可压测、有完整单元测试的工程系统。
+ **前端演示亮点**：在 React 界面中把黑盒变成白盒——对话侧边栏实时展示当前会话的 Token 预算仪表盘、Prefix Cache 命中率、每次工具调用的参数/耗时、上下文压缩前后的对比摘要，以及一键重放评测集并对比不同 Prompt / 压缩策略的得分报表。

> **核心结论**：复用 Hermes 的核心运行时与记忆分层架构，去掉重型第三方编排框架和多渠道网关包袱，在全 TypeScript 体系下聚焦“可控循环 + 分层记忆 + 压缩治本 + 评测回归”，能在简历与面试中形成极高的工程辨识度。

---

## 6. 模块核心机制小结

| 维度 | 核心设计 | 带来的工程收益 |
| --- | --- | --- |
| 架构分层 | Surfaces / Runtime / Memory / Edge 四层解耦 | 核心循环平台无关，外部存储与执行环境均可按接口插拔 |
| 无框架自研 | 原生 OpenAI SDK + 自研 Loop 与 Registry | 精确掌控前缀缓存、流式聚合、工具剪枝与异常重试 |
| 四层记忆 | 文件快照 + 原文检索 + 语义向量 + 技能流程 | 兼顾常驻低成本、历史可追溯、跨会话语义召回与经验复用 |
| 防失控刹车 | 迭代预算 + 宽限收尾 + 显式中断 | 限制单轮费用上限，中断时保护长期记忆不被脏数据污染 |
| 工程回归 | Trace 记录 + 规则不变量断言 + 离线回归评测 | 每次改动 Prompt、压缩策略或模型路由都有量化指标验证 |

---

## 7. 高频面试自测题（含答案）

1. **面试官问“你为什么不用 LangChain / LangGraph，而选择用 OpenAI SDK 手写 Agent Runtime？”应该如何回答？**

**答案：** LangChain 和 LangGraph 擅长快速搭建原型验证和固定分支的工作流，但在生产级长会话 Agent 中，我们需要精细控制字节级的 System Prompt 冻结以命中上游 Prompt Prefix Cache、在调用摘要模型前做零 LLM 成本的工具输出剪枝、按调用依赖动态并发执行工具，以及把结构化 Trace 直接接入离线评估体系。直接基于 OpenAI SDK 自研核心循环，代码量精简且完全透明可控，避免在框架厚重抽象层上绕路调试；同时核心概念（如状态持久化、工具分发、中断审批与预算控制）与 LangGraph 的图节点和检查点机制一一对应，可随时按场景选型。

2. **Hermes 的四层记忆模型中，`MEMORY.md`、`state.db`、外部向量记忆和 `skills/` 分别承担什么职责？为什么不能全塞进向量库？**

**答案：** 四层各自解决不同频率和粒度的信息存取问题：`MEMORY.md` 和 `USER.md` 存放体量极小、每轮必用的核心事实与用户习惯，靠字符上限保持高信噪比；`state.db` 留存完整原始对话，用全文关键词检索精准回溯历史细节；外部向量记忆负责跨月跨会话的语义召回与自动事实抽取；`skills/` 沉淀多步骤可复用操作流程。如果把所有内容不加区分地全塞进向量库，既会因检索漏召回丢失每轮必须遵守的基础约定，也会因原始闲聊噪声淹没真实事实，导致检索质量急剧下降。

3. **在自研 Agent 主循环中，除了“模型不再返回 `tool_calls`”，还需要设计哪些退出与保护机制？**

**答案：** 至少需要四道保护机制：第一是迭代次数与 Token 预算上限（`IterationBudget`），防止模型反复调用失败工具进入无限循环；第二是预算耗尽时的宽限收尾调用，停用工具让模型根据已有观察给出最终答复；第三是全链路 `AbortSignal` 中断支持，用户主动取消或连接断开时立即停止推理并跳过外部记忆写入，防止半成品污染记忆库；第四是错误分类恢复机制，对网络抖动退避重试、对上下文溢出触发紧急压缩后再试、对鉴权或配额错误快速失败并记录退出原因。

4. **基于 Hermes 架构用 TypeScript（Fastify + OpenAI SDK + React）做自研 Agent 项目时，最值得在简历上突出的工程指标有哪些？**

**答案：** 重点突出可量化的四类工程指标：第一是缓存与成本优化指标，包括通过三层 System Prompt 冻结提升的 Prompt Prefix Cache 命中率，以及零 LLM 工具剪枝与增量压缩带来的 Token 节省比例；第二是可靠性与隔离指标，包括单外部记忆供应商的异步串行写入、超时熔断与流式 `<memory-context>` 清洗防泄露；第三是调度与安全指标，包括数据库原子抢占保障的 At-Most-Once 定时调度与提示词注入拦截；第四是评测体系指标，基于录制 Trace 的离线自动化回归通过率、压缩前后事实问答保真度与工具选择准确率。

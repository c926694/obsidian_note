# Hermes Agent 执行环境（Environment）与定时调度（Cron & Schedule）

> **核心主线**：Hermes Agent 用 `BaseEnvironment` 把“模型决定执行什么命令”与“命令在何处执行”解耦，同时用文件锁保护的 `cron` 调度器、单工具动作压缩与安全提示词扫描支撑无人值守的后台自动化任务。  
> **本篇目标**：理解 Agent Runtime 与 Environment 工作台的边界、跨后端统一执行与状态保持机制、文件锁驱动的 At-Most-Once 定时调度与风险防控，并完成全 TypeScript（Fastify + OpenAI SDK）的工程映射。  
> **涵盖视频**：`BV1EZ346BEak`（09.1 Agent 的 Environment 实现源码）、`BV1NNGG6rEpd`（10.1 Agent Cron and Schedule）、`BV1oHGG6fEBJ`（10.2 Agent Cron and Schedule 源码）。  
> **对照源码**：`terminal_backends/environment.py`、`terminal_backends/backends.py`、`tools/environments/base.py`、`cron/jobs.py`、`cron/scheduler.py`、`cron/scheduler_tick.py`、`cron/prompt_scan.py`、`tools/cronjob_tools.py`。

---

## 1. Environment 与 Runtime 的清晰边界

在工程实现中，许多初学者会把 `child_process` 调用、工作目录切换、Docker 容器管理直接写进主循环或工具函数里，结果一旦想把本机执行换成容器沙箱或远程服务器，就要大面积改动核心编排代码。

Hermes 明确划分了两个概念：
+ **Agent Runtime**：负责上下文组装、模型多轮对话、工具路由分发、迭代预算控制与最终收尾。
+ **Environment（执行工作台）**：只负责“命令实际跑在哪里、如何隔离文件系统与环境变量、如何采集输出与退出码、以及结束后的资源清理”。

对于主循环和模型而言，Environment 是一个统一的黑盒工作台：传入命令字符串与超时时间，拿回标准输出和退出码；修改 `TERMINAL_ENV` 配置即可在多种后端之间无缝切换，对话逻辑与工具协议完全不变。

> **核心结论**：Runtime 管决策与编排，Environment 管命令执行与隔离，两者通过统一的 `execute()` 与 `cleanup()` 接口解耦。

---

## 2. Environment 抽象与多后端统一执行模型（`terminal_backends/`）

`terminal_backends/environment.py`（配合 `tools/environments/base.py` 兼容入口）和 `terminal_backends/backends.py` 实现了多后端工厂路由，支持以下执行环境：
+ **LocalEnvironment**：在本机直接运行，适合本地开发与轻量任务。
+ **DockerEnvironment**：基于容器隔离文件系统、网络与资源配额（CPU、内存、磁盘、`/dev/shm`），支持会话级容器隔离（会话结束后自动回收，避免跨进程残留）和启动时的孤儿容器清理器（`_maybe_reap_docker_orphans`）。
+ **SSHEnvironment**：连接远程主机执行命令并支持文件同步。
+ **云端沙箱后端**：Modal（支持自托管直连 `direct` 与托管网关 `managed`）、Daytona、Vercel Sandbox。

### 2.1 Spawn-Per-Call 与跨调用状态保持

一个经典的工程难点在于：如果每次执行命令都维持同一个交互式长驻 Shell 管道（PTY），一旦某条命令挂起或输出乱码，整个会话状态就会被污染；但如果每次都起一个全新的 `bash -c` 进程，上一条 `cd /app` 或 `export FOO=1` 就会丢失。

Hermes 采用了 **Unified Spawn-Per-Call + 会话快照** 模型：
1. **初始化快照**：环境初始化时抓取一次会话环境变量、函数与别名作为快照。
2. **每条命令独立进程**：每次 `execute()` 启动全新的 `bash -c` 子进程，先通过 `_wrap_command_script` 重新加载快照与当前工作目录（CWD），再执行目标命令。
3. **带内标记回传 CWD**：命令结束时通过临时文件（本机）或标准输出带内哨兵标记（远程，`_cwd_marker`）将变更后的 `cwd` 回写，实现既像持久化终端一样保留目录，又具备独立进程的超时终止与故障隔离能力。
4. **父子委托隔离（`_shell_state_chain`）**：当父 Agent 派生子任务共享同一个沙箱时，利用 `ContextVar` 维护独立的任务级 Shell 状态链，防止子任务的 `export` 反向污染父任务的环境变量。
5. **故障分类与活动心跳**：区分“命令返回非零退出码（正常业务结果）”与“基础设施断连（`EnvironmentConnectionError`）”，后者不会被缓存为坏后端，恢复后可自动重试；长耗时命令执行期间通过 `touch_activity_if_due()` 每 10 秒上报一次存活心跳，防止网关误判超时强杀。

> **核心结论**：独立子进程执行加快照回放，兼顾了工作目录延续性与超时强杀的稳定性，是 Agent 终端工作台最稳健的实现方式。

---

## 3. Cron & Schedule 定时任务调度体系（`cron/`）

一个自主运行的 Agent 不仅响应用户即时提问，还需要按预定时间在后台主动执行任务（例如每天早上 9 点抓取行业动态并整理发送、每隔两小时巡检服务状态）。Hermes 没有绑定操作系统层的 `crontab`，也没有引入重型外部队列，而是自研了一套轻量、跨平台、带进程锁的定时调度模块。

```mermaid
flowchart TD
    Create["Agent 调用单工具 cronjob_manage<br/>或 API 创建定时任务"] --> Scan["cron/prompt_scan.py 安全扫描<br/>拦截注入指令、密钥外泄与不可见字符"]
    Scan --> Store["加写锁原子更新 jobs.json<br/>解析 Cron/Interval 写入 next_run_at"]
    Ticker["后台 Ticker 每 60 秒触发 tick()"] --> Lock{"获取跨进程文件锁<br/>_acquire_tick_lock"}
    Lock -- "锁已被占用" --> Skip["直接返回 0，避免多进程重复执行"]
    Lock -- "拿到锁" --> Due["get_due_jobs() 扫描 next_run_at <= now"]
    Due --> Advance["先推进周期任务的 next_run_at<br/>保障 At-Most-Once 语义"]
    Advance --> Dispatch{"任务类型分支"}
    Dispatch -- "纯脚本模式 (no_agent)" --> Script["直接运行指定脚本，零 LLM 成本"]
    Dispatch -- "Agent 模式" --> AgentRun["构造独立 Session ID + 加载 Skills<br/>禁用高危自繁殖工具后运行 Agent"]
    Script --> Output["保存执行日志到 cron/output/ 并投递结果"]
    AgentRun --> Output
```

### 3.1 数据存储与调度解析（`cron/jobs.py`）

+ **存储位置**：作业清单保存在 `{HERMES_HOME}/cron/jobs.json`，写入前持有 `jobs.lock` 并执行原子写盘；单次运行日志与输出保存在 `cron/output/` 目录。
+ **多种时间表达式**：`parse_schedule()` 支持标准 Cron 表达式、固定时间间隔（如每隔 N 分钟，支持 `repeat` 重复次数上限）与单次定时，解析后统一计算并写入 `next_run_at`。
+ **积压快进策略**：若服务停机导致某个周期任务错过多期触发点，扫描到期任务时会把 `next_run_at` 快进到未来时间点，本轮最多只补跑一次，防止恢复上线后雪崩式连发几十次历史积压任务。
+ **跨任务上下文联动**：作业支持 `context_from` 字段，允许把前序定时任务的输出注入后续任务，构成轻量定时流水线。

### 3.2 跨进程防重入与 At-Most-Once 语义（`cron/scheduler_tick.py`）

网关常驻进程或独立守护进程每 60 秒调用一次 `tick()`，其核心保障机制包括：
1. **跨进程文件锁**：通过 `_acquire_tick_lock()` 确保存储目录下同一时刻仅有一个调度进程在扫描与派发，避免网关进程、CLI 手动 `tick` 与外部守护进程并发重复拉起同一个任务。
2. **先推进、后执行（At-Most-Once）**：在真正派发周期任务前，先在锁内调用 `advance_next_runs()` 持久化更新下一轮 `next_run_at`。如果磁盘只读或持久化失败，直接跳过本轮周期任务（`_advance_or_drop_recurring`），确保崩溃重启后不会出现重复扣费或重复发送消息。
3. **空闲快速通道与孤儿清理**：无到期任务时跳过配置重载与线程池初始化，但仍执行 `_sweep_mcp_orphans()` 清理崩溃作业残留的孤儿子进程。
4. **并行与串行分区**：带特定工作目录冲突约束的作业串行执行，其余独立作业提交到有界并行池并发处理。

### 3.3 单工具动作压缩与无人值守安全防线（`tools/cronjob_tools.py` & `cron/prompt_scan.py`）

+ **单工具 Schema 压缩**：Hermes 没有把创建、查看、暂停、恢复、更新、删除定时任务暴露成 6 个独立工具，而是收拢为一个动作导向工具 `cronjob_manage(action=...)`，减少每轮 API 请求的 Tools Schema Token 消耗。
+ **无人值守防线**：后台定时任务运行时没有用户在场审批，一旦提示词遭注入或循环递归创建新定时任务代价极高。Hermes 在两层做好防护：
  - **运行时约束**：为定时任务分配独立 Session ID，跳过部分高风险交互与自繁殖定时任务工具，并设置独立的非活跃超时看门狗（`HERMES_CRON_TIMEOUT`）。
  - **分级威胁扫描（`cron/prompt_scan.py`）**：对用户输入的短定时提示词启用严格扫描（`_scan_cron_prompt`），拦截经典提示词注入（`ignore previous instructions`）、密钥读取（`cat .env` / `id_rsa`）、敏感凭据外传（`curl ... $API_KEY`）以及隐形 Unicode 零宽字符（同时精准放行合法 Emoji 中的 ZWJ 连接符）；而对拼装了已审核 Skill 文档的完整提示词改用宽松规则（`_scan_cron_skill_assembled`），防止安全文档或排查手册里作为说明出现的命令文本触发误杀。

> **核心结论**：定时调度系统的核心难点不在定时器本身，而在防多进程重复执行、崩溃不重发、单工具精简 Schema 以及无人值守场景的提示词注入拦截。

---

## 4. TypeScript（Fastify + OpenAI SDK）复刻设计映射

在全 TypeScript 架构中，可以将执行环境与定时调度分别实现为 `src/env/` 与 `src/cron/` 两个独立子模块，并直接对接 Fastify 生命周期钩子（`onReady` 启动调度器，`onClose` 优雅排空与清理）：

### 4.1 目录与接口设计

+ `src/env/types.ts`：`ExecutionEnvironment` 接口与 `ExecResult` 类型。
+ `src/env/local-env.ts` / `src/env/docker-env.ts`：基于 `node:child_process`（`spawn`）或 `dockerode` 实现 Spawn-Per-Call、超时终止（`AbortSignal` + 进程组清理）与工作目录持久化。
+ `src/cron/store.ts`：基于 PostgreSQL / SQLite（或带文件锁的 JSON）存储定时任务表，利用条件更新（`UPDATE cron_jobs SET next_run_at = $next, locked_until = $lock WHERE id = $id AND next_run_at <= $now`）天然实现多实例防重入与 At-Most-Once 语义。
+ `src/cron/scanner.ts`：定时任务提示词注入与凭据外传扫描器。
+ `src/cron/scheduler.ts`：60 秒周期 Tick 循环、脚本/Agent 双执行模式与运行记录持久化，供 React 前端展示任务列表与每次执行日志。

```ts
export interface ExecOptions {
  timeoutMs?: number;
  cwd?: string;
  signal?: AbortSignal;
  onHeartbeat?: (elapsedSec: number) => void;
}

export interface ExecResult {
  stdout: string;
  stderr: string;
  exitCode: number | null;
  timedOut: boolean;
  cwd: string;
}

// 统一执行环境抽象，屏蔽本机与 Docker 容器差异
export interface ExecutionEnvironment {
  readonly kind: "local" | "docker" | "remote";
  initialize(): Promise<void>;
  execute(command: string, options?: ExecOptions): Promise<ExecResult>;
  cleanup(): Promise<void>;
}

export interface CronJobRecord {
  id: string;
  name: string;
  scheduleType: "cron" | "interval" | "once";
  scheduleExpr: string;
  mode: "agent" | "script";
  prompt?: string;
  scriptPath?: string;
  enabled: boolean;
  maxRepeats?: number;
  runCount: number;
  nextRunAt: Date;
  lastRunAt?: Date;
}
```

### 4.2 Fastify 服务端与前端联动要点

+ 在 Fastify 中，通过数据库乐观锁/原子抢占语句替代本地文件锁，即使后端水平扩容到多实例也能安全执行定时任务。
+ 暴露单工具 `cronjob_manage` 给 OpenAI SDK，同时暴露 REST 接口 `GET/POST/PATCH/DELETE /api/cron/jobs` 和 `GET /api/cron/jobs/:id/runs` 给 React 前端，让用户既能在对话里用自然语言说“每天 9 点帮我检查一次”，也能在网页看板里手动暂停、立即触发或查看历史执行轨迹。

> **核心结论**：在 TypeScript 服务端复刻时，用数据库原子更新替换本地文件锁，既保留了 Hermes 的 At-Most-Once 调度模型，又天然适配多实例 Web 部署。

---

## 5. 模块核心机制小结

| 机制/概念 | 解决的问题 | 一句话要点 |
| --- | --- | --- |
| `BaseEnvironment` 抽象 | 命令执行逻辑与具体本机/容器/远程部署紧耦合 | 统一暴露 `execute` 与 `cleanup`，切换配置即可更换底层沙箱 |
| Spawn-Per-Call + 会话快照 | 交互式长驻 Shell 易污染，纯无状态子进程丢目录 | 每次独立起子进程重放快照，靠带内标记持久化 CWD |
| 文件锁 + 先推进 `next_run_at` | 多进程并发扫描导致任务重复执行或崩溃重发 | 锁内先持久化推进下次运行时间再派发，保障 At-Most-Once |
| 单工具动作压缩（`cronjob_manage`） | 定时任务 CRUD 暴露多个工具挤占每轮上下文预算 | 合并为带 `action` 参数的单一工具，显著减少 Schema Token |
| 双级 Cron 提示词扫描 | 无人值守定时任务面临提示词注入与凭据外泄风险 | 对用户原始指令严查命令与隐形字符，对已审 Skill 正文放宽防误杀 |

---

## 6. 高频面试自测题（含答案）

1. **Hermes 的终端工具采用“每次调用起新子进程 + 回放快照”的设计原因是什么？**

**答案：** 长期维持交互式 Shell 管道存在严重的状态脆弱性：一旦某条命令卡住、产生未闭合引号或输出控制字符，整个终端管道就会进入未知状态，难以干净恢复，超时终止也容易误伤后续命令。采用 Spawn-Per-Call 模式时，每条命令都在独立的 `bash -c` 子进程里执行，超时可直接按进程组安全终止；同时通过初始化环境快照和命令末尾的 CWD 哨兵标记，把工作目录与环境变量延续给下一次调用，兼顾了状态连续性与故障隔离。

2. **定时任务调度器为什么要先更新 `next_run_at` 再启动作业执行？如果倒过来会有什么后果？**

**答案：** 先在锁内持久化推进 `next_run_at` 是为了保证 At-Most-Once（至多执行一次）语义。如果先执行作业、等跑完后再更新 `next_run_at`，一旦作业耗时超过 60 秒进入下一次 Tick，或者进程在作业执行到一半时意外重启，调度器就会再次看到 `next_run_at <= now` 并重复拉起同一任务，造成重复扣费、重复发消息甚至并发写坏状态。先推进时间再派发，并配合进程锁或数据库原子抢占，就能彻底杜绝重复触发。

3. **为什么 Hermes 要把定时任务的增删改查暂停合并为一个 `cronjob_manage` 工具？**

**答案：** 在 Function Calling 协议中，每个注册的工具名称、描述和 JSON Schema 都会在每一轮模型请求中完整发送并计入输入 Token。如果定时任务、记忆管理、技能管理等每个子系统都暴露五六个 CRUD 工具，工具定义很快就会膨胀到数千 Token，既增加每轮费用又降低模型选择工具的准确率。将同域低频管理操作收拢为单一动作导向工具，是控制 Schema 膨胀的经典工程优化。

4. **为什么 `cron/prompt_scan.py` 要把用户原始定时指令和拼装 Skill 后的完整提示词分成两套扫描规则？**

**答案：** 两者的威胁面与文本形态完全不同。用户自己输入的定时任务指令很短，正常情况下绝不应该包含 `cat ~/.hermes/.env` 或 `rm -rf /`，一旦出现就是明确风险，必须严格拦截；但加载进来的 Skill Markdown 正文往往包含安全规范、事故复盘或排查手册，文字里经常在叙述举例时提及这些命令，如果套用同一套严格命令正则会导致大面积误杀。因此 Hermes 对已审核的 Skill 拼装正文仅保留“忽略先前指令”这类纯注入语句检测，同时剥离隐形 Unicode 字符。

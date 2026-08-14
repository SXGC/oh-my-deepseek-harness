# deepseek harness 内置了哪些插件?

[English](README.md) | 中文

DeepSeek Harness 是一个建立在 Cordis 之上的插件化 agent harness——**一切皆插件**。所谓「内置插件」，指的是 `dsh` 基础 profile 默认装配的那一层：`packages/bundle/base/cordis.patch.yml` 里的 74 个插件行。所有 profile（`headless`、`web-app` 等）都以它为第一层补丁，再往上叠加自己的插件。

npm scope 统一是 `@deepseek-ai/dsh-<name>`，下表省略 `@deepseek-ai/` 前缀。

## core — 产品主干

| 插件 | 简介 |
|---|---|
| `dsh-agent` | Agent 接口、注册表、发起者 scope 与事件词汇 |
| `dsh-agent-loop` | 具体的 agent 循环实现（可整体替换） |
| `dsh-agent-default-model` | 各 Agent 入口共享的默认模型选择 |
| `dsh-session` | 事件溯源的会话存储 |
| `dsh-system-prompt` | 系统提示词装配注册表 |
| `dsh-tools` | 工具注册表与执行流水线 |

## llm — 模型接入

| 插件 | 简介 |
|---|---|
| `dsh-llm` | provider 中立的 LLM 服务定义（Service Definition） |
| `dsh-llm-deepseek` | DeepSeek chat-completions 适配器 |
| `dsh-llm-pi-ai` | 基于 pi-ai 的 DeepSeek 适配器，作为设计验证孪生实现 |
| `dsh-llm-retry` | 按 provider 路由的请求重试策略 |
| `dsh-token-meter` | 支持重放的 token 计量服务（`ctx.tokenMeter`） |

## fs — 文件系统

| 插件 | 简介 |
|---|---|
| `dsh-tool-fs` | 模型可见的 read / write / edit 工具 |
| `dsh-tool-fs-search` | glob / grep 发现工具，基于打包的 ripgrep |
| `dsh-tool-str-replace-editor` | view / create / 字面替换 / 插入行工具 |
| `dsh-fs-sandbox` | 按逐调用沙箱模式围栏写入的文件系统实现，读取直通 |
| `dsh-fs-observation-policy` | 已观察状态、先读后改、写入版本校验策略 |

## shell / subprocess — 命令执行

| 插件 | 简介 |
|---|---|
| `dsh-tool-bash` | 模型可见的 bash 工具，支持后台任务与沙箱升级 |
| `dsh-tool-pwsh` | 模型可见的 pwsh 工具 |
| `dsh-bash-sandbox` | 经 `ctx.sandbox` 约束每条命令的 bash 执行器实现 |
| `dsh-pwsh-sandbox` | 经 `ctx.sandbox` 约束的 PowerShell 执行器实现 |
| `dsh-shell-env` | 与工具无关的托管 `DSH_*` 环境变量注册表 |
| `dsh-subprocess-local` | 本地子进程实现（进程树管理） |

## sandbox — 进程隔离

| 插件 | 简介 |
|---|---|
| `dsh-sandbox-local` | bwrap / landlock-run / macOS Seatbelt / Windows 受限令牌后端，功能探测、失败即拒 |
| `dsh-sandbox-policy` | 逐调用沙箱策略解析，提供会话模式与工作区根 |

## web

| 插件 | 简介 |
|---|---|
| `dsh-web` | web 能力 seam（`ctx.web`）：搜索/抓取 provider 注册与错误分类 |
| `dsh-web-search-deepseek` | DeepSeek 原生 web_search provider |
| `dsh-tool-web` | 模型可见的 web_search / web_fetch 工具 |

## subagent — 子代理

| 插件 | 简介 |
|---|---|
| `dsh-subagent` | 子代理 seam（`ctx.subagents`），命名 provider 注册表 |
| `dsh-subagent-spawn-in-process` | 进程内全新子代理后端 |
| `dsh-subagent-fork-in-process` | 进程内 fork 后端，以父会话日志前缀播种 |
| `dsh-tool-subagent` | 模型可见的委派工具 |
| `dsh-tool-subagent-control` | 全局命名的 send_message / interrupt_agent / list_agents |
| `dsh-tool-subagent-report` | 子代理侧作用域的 report 工具 |

## workflow / jobs — 编排与后台任务

| 插件 | 简介 |
|---|---|
| `dsh-workflow-worker-thread` | worker 线程编排引擎，把 `agent()` 调用桥回 `ctx.subagents` |
| `dsh-tool-workflow` | 运行 JavaScript 编排脚本的 workflow 工具 |
| `dsh-tool-ralph` | 基于 fresh-agent 的 Ralph 循环工具 |
| `dsh-jobs-local` | 进程内后台任务注册表实现 |
| `dsh-tool-jobs` | job_output / job_list / job_kill 控制工具 |

## skill — 技能

| 插件 | 简介 |
|---|---|
| `dsh-skill` | 技能 provider 注册表 |
| `dsh-skill-filesystem` | 本地文件系统技能 provider |
| `dsh-skill-badge` | 内置的 dsh badge 示例技能 |
| `dsh-tool-skill` | 模型可见的技能加载工具 |

## goal / plan / todo — 任务状态

| 插件 | 简介 |
|---|---|
| `dsh-goal` | 事件溯源的同会话目标状态与生命周期服务 |
| `dsh-goal-round-driver` | 带竞态围栏的目标轮次驱动 |
| `dsh-tool-goal` | 带执行期权限校验的目标工具 |
| `dsh-command-goal` | `/goal` 斜杠命令 |
| `dsh-plan-mode` | 记录到会话日志的 plan 模式：斜杠命令进入、人工确认退出 |
| `dsh-tool-todo` | todo_write 工具 |

## compaction — 上下文压缩

| 插件 | 简介 |
|---|---|
| `dsh-compaction-basic` | token 计量驱动的压缩策略与 LLM 摘要后端 |
| `dsh-compaction-tool-result-pruner` | 可重放、不调模型的头/中/尾裁剪 |
| `dsh-command-compact` | `/compact` 显式压缩命令 |

## session — 会话数据面

| 插件 | 简介 |
|---|---|
| `dsh-session-persistence-jsonl` | JSONL 持久化后端 |
| `dsh-session-projection` | 会话投影 seam：投影类型表、provider 契约与注册表 |
| `dsh-session-checkpoint-policy` | 模型请求与工具副作用前的语义化持久化检查点 |
| `dsh-session-title` | 日志驱动的标题服务与 provider 注册表 |
| `dsh-session-title-first-prompt-llm` | 用首条消息经 LLM 生成标题 |
| `dsh-session-telemetry-otel` | OpenTelemetry 遥测后端 |
| `dsh-session-query-sqlite` | 带 SQLite FTS5 全文检索的会话查询后端 |

## interaction — 人机协作

| 插件 | 简介 |
|---|---|
| `dsh-user-approval` | 审批 seam（`ctx.approval`），经 waterfall 派发，默认失败即拒 |
| `dsh-user-questions` | 运行中向人类提问的 seam（`ctx.userQuestions`） |
| `dsh-permission-presets` | 产品级权限预设，打包沙箱模式与审批策略两个开关 |
| `dsh-commands` | 插件持有的人类命令注册表 |
| `dsh-command-feedback` | 只写日志的 `/feedback` 反馈命令 |

## guard — 循环卫生

| 插件 | 简介 |
|---|---|
| `dsh-repeat-tool-reminder` | 检测到重复的同一工具调用时给出提醒 |
| `dsh-tool-call-timeout-policy` | 逐工具超时截止，超时返回 `TOOL_TIMEOUT` |

## 存储与基础设施

| 插件 | 简介 |
|---|---|
| `dsh-attachment-local` | DSH_HOME 下的内容寻址附件存储 |
| `dsh-spill-local` | 会话私有的本地溢出文件存储 |
| `dsh-spill-policy` | 超大工具结果替换为预览 + 溢出文件路径 |
| `dsh-settings-file` | settings.yaml 文件设置 provider |
| `dsh-credentials-local` | `$DSH_HOME/.env` 叠加进程环境的凭据 provider |
| `dsh-agent-instructions` | 加载 AGENTS.md / CLAUDE.md 工作区指令 |
| `dsh-typert-registry` | 生成的包反射与 Zod schema 运行时注册表 |
| `dsh-typert-loader` | Typert 生成产物的 Loader 集成 |
| `dsh-api-gateway` | Typert Remote Host 派发与 Client API 端点 |

## 基础层之上的 profile

| bundle | 叠加内容 |
|---|---|
| `dsh-headless` | 一次性任务运行器：直接跑 core 的 Agent/Session，无 Host、HTTP 或浏览器层 |
| `dsh-web-app` | 浏览器界面层：前端 dist 服务、web 面向的提示词、bash 运行时变量，以及 `packages/client/` 下的一整套 `ui-*` 插件 |

## 说明

- 这只是**默认装配**的一层。仓库共有 219 个工作区包，其余是 client UI 插件、示例 bundle、测试支撑与工具库，可按需在 `cordis.yml` 中加载。
- 每个插件可从 `cordis.yml` 的 `config:` 块配置，完整字段见 `docs/config-catalog.md`；模型可见的工具 schema 见 `docs/tool-catalog.md`。
- 能力（capability）以 seam 形式拆成 Service Definition / Service Provider / Consumer 三种角色，因此上表中同一能力常见「seam + 具体实现 + 模型工具」三个包并列。

# Which Plugins Does DeepSeek Harness Ship With?

English | [中文](README.zh.md)

DeepSeek Harness is a plugin-based agent harness built on Cordis: **everything is a plugin**. "Built-in plugins" means the layer the `dsh` base profile assembles by default — the 78 plugin rows in `packages/bundle/base/cordis.patch.yml`, covering 77 distinct packages (`dsh-tool-subagent` is mounted twice under different config). Every profile (`headless`, `web-app`, …) takes that as its first patch layer and stacks its own plugins on top.

Not every row is live in a given process: the bash and pwsh rows are platform-exclusive, `dsh-skill-badge` ships `disabled: true`, and `dsh-session-telemetry-otel` is mounted but reports nothing until `DSH_TELEMETRY_MODE` opts in.

Harness packages are published under `@deepseek-ai/dsh-<name>`; the two vendored Cordis plugins keep `@deepseek-ai/cordis-plugin-<name>` names. The tables below drop the `@deepseek-ai/` prefix.

## Cordis runtime — Vendored foundation

| Plugin | What it does |
|---|---|
| `cordis-plugin-timer` | Disposal-aware timer service for Cordis; the first row of the base layer |
| `cordis-plugin-hmr` | Hot module replacement for loader-managed plugins, watching `root: ['.']` |

## core — Product spine

| Plugin | What it does |
|---|---|
| `dsh-agent` | Agent interface, registry, initiator scope, and event vocabulary |
| `dsh-agent-loop` | The concrete agent loop (swappable as a whole) |
| `dsh-agent-default-model` | Default model selection shared by every Agent entry point |
| `dsh-session` | Event-sourced session store |
| `dsh-system-prompt` | System prompt assembly registry |
| `dsh-tools` | Tool registry and execution pipeline |

## llm — Model access

| Plugin | What it does |
|---|---|
| `dsh-llm` | Provider-neutral LLM Service Definition |
| `dsh-llm-deepseek` | DeepSeek chat-completions adapter |
| `dsh-llm-pi-ai` | pi-ai-backed DeepSeek adapter, the design-verification twin of the above |
| `dsh-llm-retry` | Provider-routed request retry policy |
| `dsh-token-meter` | Replay-aware token measurement service (`ctx.tokenMeter`) |

## fs — Filesystem

| Plugin | What it does |
|---|---|
| `dsh-tool-fs` | Model-facing read / write / edit tools |
| `dsh-tool-fs-search` | glob / grep discovery tools backed by the packaged ripgrep |
| `dsh-tool-str-replace-editor` | view / create / literal replace / insert-line tool |
| `dsh-fs-sandbox` | Filesystem implementation that fences mutation by per-call sandbox mode; reads pass through |
| `dsh-fs-observation-policy` | Observed-state, read-before-edit, and version-guarded write/edit policy |

## shell / subprocess — Command execution

| Plugin | What it does |
|---|---|
| `dsh-tool-bash` | Model-facing bash tool with background-job and sandbox-escalation support (non-Windows only) |
| `dsh-tool-pwsh` | Model-facing pwsh tool (Windows only) |
| `dsh-bash-sandbox` | Bash executor that confines every command through `ctx.sandbox` (non-Windows only) |
| `dsh-pwsh-sandbox` | PowerShell executor confined through `ctx.sandbox` (Windows only) |
| `dsh-shell-env` | Tool-independent managed `DSH_*` shell environment registry |
| `dsh-subprocess-local` | Local subprocess implementation with process-tree management |

## sandbox — Process confinement

| Plugin | What it does |
|---|---|
| `dsh-sandbox-local` | bwrap / landlock-run / macOS Seatbelt / Windows restricted-token backends — functionally probed, fail-closed |
| `dsh-sandbox-policy` | Per-call sandbox policy resolver plus each session's mode and workspace root |

## web

| Plugin | What it does |
|---|---|
| `dsh-web` | Web capability seam (`ctx.web`): search/fetch provider registry and error taxonomy |
| `dsh-web-search-deepseek` | DeepSeek-backed native web_search provider |
| `dsh-tool-web` | Model-facing web_search / web_fetch tools |

## subagent

| Plugin | What it does |
|---|---|
| `dsh-subagent` | Subagent seam (`ctx.subagents`), a named-provider registry |
| `dsh-subagent-spawn-in-process` | In-process backend running a fresh child agent |
| `dsh-subagent-fork-in-process` | In-process fork backend seeded with a prefix of the parent's log |
| `dsh-tool-subagent` | Model-facing delegation tool |
| `dsh-tool-subagent-control` | Globally named send_message / interrupt_agent |
| `dsh-tool-subagent-control/list-agents` | Separately loaded row registering the global list_agents tool, so a deployment can deliver continuations without exposing discovery |
| `dsh-tool-subagent-report` | Child-scoped report tool |

## workflow / jobs — Orchestration and background work

| Plugin | What it does |
|---|---|
| `dsh-workflow-worker-thread` | Worker-thread orchestration engine bridging `agent()` calls back to `ctx.subagents` |
| `dsh-tool-workflow` | Runs model-written JavaScript orchestration scripts |
| `dsh-tool-ralph` | Fresh-agent Ralph loop over the workflow and subagent seams |
| `dsh-jobs-local` | Process-local background job registry |
| `dsh-tool-jobs` | job_output / job_list / job_kill control tools |

## skill

| Plugin | What it does |
|---|---|
| `dsh-skill` | Agent skill provider registry |
| `dsh-skill-filesystem` | Local filesystem skill provider |
| `dsh-skill-badge` | Bundled dsh badge sample skill, mounted `disabled: true` |
| `dsh-tool-skill` | Model-facing skill loading tool |

## goal / plan / todo — Task state

| Plugin | What it does |
|---|---|
| `dsh-goal` | Event-sourced same-session goal state and lifecycle service |
| `dsh-goal-round-driver` | Race-fenced goal-round driver |
| `dsh-tool-goal` | Goal tools with execution-time authority checks |
| `dsh-command-goal` | `/goal` slash command |
| `dsh-plan-mode` | Log-backed plan mode: slash command to enter, human-reviewed exit |
| `dsh-tool-todo` | todo_write tool |

## compaction — Context compaction

| Plugin | What it does |
|---|---|
| `dsh-compaction-basic` | Token-meter-driven compaction policy with an LLM summarization backend |
| `dsh-compaction-tool-result-pruner` | Replay-safe, model-free head/middle/tail pruning |
| `dsh-command-compact` | `/compact` explicit compaction command |

## session — Durable session data plane

| Plugin | What it does |
|---|---|
| `dsh-session-persistence-jsonl` | JSONL persistence backend |
| `dsh-session-projection` | Projection seam: type table, provider contract, and registry |
| `dsh-session-checkpoint-policy` | Semantic durability checkpoints before model requests and tool side effects |
| `dsh-session-title` | Log-backed title service and provider registry |
| `dsh-session-title-first-prompt-llm` | Derives a title from the first message via the LLM |
| `dsh-session-telemetry-otel` | OpenTelemetry telemetry backend |
| `dsh-session-query-sqlite` | Session query backend with SQLite FTS5 full-text search |

## interaction — Human collaboration

| Plugin | What it does |
|---|---|
| `dsh-user-approval` | Approval seam (`ctx.approval`) dispatched over a waterfall, fail-closed by default |
| `dsh-user-questions` | Seam for asking the human mid-run (`ctx.userQuestions`) |
| `dsh-permission-presets` | Product-level permission presets bundling the sandbox-mode and approval-policy knobs |
| `dsh-commands` | Plugin-owned human command registry |
| `dsh-command-feedback` | Log-only `/feedback` command |

## guard — Loop hygiene

| Plugin | What it does |
|---|---|
| `dsh-repeat-tool-reminder` | Advisory reminder when the agent loops on identical tool calls |
| `dsh-tool-call-timeout-policy` | Per-tool deadline that returns `TOOL_TIMEOUT` when it wins |

## Storage and infrastructure

| Plugin | What it does |
|---|---|
| `dsh-attachment-local` | Content-addressed attachment storage under DSH_HOME |
| `dsh-spill-local` | Private session-scoped local spill files |
| `dsh-spill-policy` | Replaces oversized tool results with a preview plus a spill-file path |
| `dsh-settings-file` | File-backed settings provider (settings.yaml) |
| `dsh-credentials-local` | Credentials from `$DSH_HOME/.env` over the live process environment |
| `dsh-agent-instructions` | Loads AGENTS.md / CLAUDE.md workspace instructions |
| `dsh-typert-registry` | Runtime registry for generated package reflection and Zod schemas |
| `dsh-typert-loader` | Loader integration for generated Typert contributions |
| `dsh-api-gateway` | Typert Remote Host dispatcher and Client API endpoint |

## Profiles above the base layer

| Bundle | What it adds |
|---|---|
| `dsh-headless` | One-shot task runner: core Agent/Session directly, no Host, HTTP, or browser layer |
| `dsh-web-app` | Browser surface: frontend dist serving, web-surface prompt, bash runtime variables, and the `ui-*` plugins under `packages/client/` |

## Product plugins outside the default layer

These register model-facing tools but are absent from the base layer; a composition opts into them from `cordis.yml`.

| Plugin | What it adds |
|---|---|
| `dsh-schedule` | `schedule_create` / `schedule_list` / `schedule_delete`: Session-scoped durable reminders that return to the same conversation. Opt-in overlay: `examples/web-schedule/cordis.yml` |
| `dsh-tool-cordis` | Five tools over the live Cordis runtime in the current process, the self-modification path. Needs `dsh-cordis-host-runner`; opt-in overlay: `examples/web-cordis/cordis.yml` |
| `dsh-tool-terminal` | `terminal_open` / `send` / `read` / `signal` / `close` / `list` over `ctx.terminals` |
| `dsh-tool-bash-persistent` | `bash(command)` backed by one owner-scoped persistent shell instead of per-call execution |
| `dsh-tool-lsp` | One read-only `lsp` tool with four operations for precise code navigation |
| `dsh-tool-session-query` | `session_search` / `session_event_search` / `session_trace` / `session_event_trace` / `session_event_read` |
| `dsh-tool-ask-user` | `ask_user_question`, letting the model ask the human for a choice or missing information mid-run |

Alternate Service Providers sit at the same opt-in level: `dsh-web-search-exa`, `dsh-web-search-perplexity`, `dsh-web-fetch-http`, `dsh-subagent-claude-code`, `dsh-subagent-codex`, `dsh-subagent-acp`, `dsh-mcp-client`, `dsh-hooks-claude-code`, `dsh-hooks-codex`, `dsh-session-persistence-sqlite`, `dsh-bash-local` / `dsh-pwsh-local` (unsandboxed), and the E2B trio `dsh-e2b` / `dsh-fs-e2b` / `dsh-subprocess-e2b`.

## Notes

- This is only the **default** layer. The repository holds 219 workspace packages; the rest are the opt-in product plugins and providers listed above, client UI plugins, demo bundles, test support, and utility libraries, all loadable on demand from `cordis.yml`.
- Every plugin is configurable from a `cordis.yml` `config:` block; the full field reference is `docs/config-catalog.md`, and the model-facing tool schemas are in `docs/tool-catalog.md`.
- Capabilities are split into Service Definition / Service Provider / Consumer roles, which is why one capability often appears above as three packages side by side: the seam, a concrete implementation, and the model-facing tool.

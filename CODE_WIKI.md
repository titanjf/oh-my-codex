# oh-my-codex (OMX) Code Wiki

> 版本: 0.16.4 | 许可证: MIT | 作者: Yeachan Heo
> 仓库: https://github.com/Yeachan-Heo/oh-my-codex

---

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [技术栈与依赖](#3-技术栈与依赖)
4. [目录结构](#4-目录结构)
5. [核心模块详解](#5-核心模块详解)
   - 5.1 [CLI 模块](#51-cli-模块)
   - 5.2 [Team 模块](#52-team-模块)
   - 5.3 [Hooks 模块](#53-hooks-模块)
   - 5.4 [Runtime 模块](#54-runtime-模块)
   - 5.5 [MCP 模块](#55-mcp-模块)
   - 5.6 [HUD 模块](#56-hud-模块)
   - 5.7 [Config 模块](#57-config-模块)
   - 5.8 [Notifications 模块](#58-notifications-模块)
   - 5.9 [State 模块](#59-state-模块)
   - 5.10 [Ralph 模块](#510-ralph-模块)
   - 5.11 [Wiki 模块](#511-wiki-模块)
   - 5.12 [Adapt 模块](#512-adapt-模块)
   - 5.13 [Catalog 模块](#513-catalog-模块)
   - 5.14 [Agents 模块](#514-agents-模块)
   - 5.15 [Planning 模块](#515-planning-模块)
   - 5.16 [Pipeline 模块](#516-pipeline-模块)
6. [Rust Crates 详解](#6-rust-crates-详解)
   - 6.1 [omx-explore](#61-omx-explore)
   - 6.2 [omx-mux](#62-omx-mux)
   - 6.3 [omx-runtime-core](#63-omx-runtime-core)
   - 6.4 [omx-runtime](#64-omx-runtime)
   - 6.5 [omx-sparkshell](#65-omx-sparkshell)
7. [Skills 与 Prompts 体系](#7-skills-与-prompts-体系)
8. [模块间依赖关系](#8-模块间依赖关系)
9. [数据流与状态管理](#9-数据流与状态管理)
10. [构建与运行](#10-构建与运行)
11. [测试体系](#11-测试体系)
12. [CI/CD 流程](#12-cicd-流程)

---

## 1. 项目概述

**oh-my-codex (OMX)** 是一个面向 [OpenAI Codex CLI](https://github.com/openai/codex) 的多代理编排层。它不替代 Codex，而是在 Codex 之上构建了更强的工作流层，提供：

- **30+ 专业代理提示词**：作为 Codex CLI 斜杠命令使用
- **35+ 工作流技能**：以 SKILL.md 文件形式提供可复用的工作流
- **AGENTS.md 编排大脑**：项目级指导与角色路由
- **MCP 服务器**：状态管理、项目记忆和记事本
- **CLI 工具 (omx)**：安装、诊断和管理
- **通知钩子**：工作流追踪与多平台通知

### 核心工作流

```
$deep-interview → $ralplan → $team / $ralph → $ultragoal
   (需求澄清)     (计划审批)   (并行执行/持续完成)  (持久化目标)
```

### 设计理念

OMX **不替代 Codex**，而是为其添加更好的工作层：
- **Codex** 执行实际的代理工作
- **OMX 角色关键词** 使有用的角色可复用
- **OMX 技能** 使常见工作流可复用
- **`.omx/`** 存储计划、日志、记忆和运行时状态

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户交互层                                │
│  omx CLI ─── omx team ─── omx ralph ─── omx explore ─── ...    │
└──────────────┬──────────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────────┐
│                      编排与调度层                                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │  Team    │ │  Ralph   │ │  Hooks   │ │  Prompt Guidance  │  │
│  │Orchestr. │ │ Runtime  │ │ Engine   │ │  Contract         │  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────────┬──────────┘  │
└───────┼─────────────┼────────────┼────────────────┼─────────────┘
        │             │            │                │
┌───────▼─────────────▼────────────▼────────────────▼─────────────┐
│                       运行时层                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │ Runtime  │ │  State   │ │   HUD    │ │  Notifications    │  │
│  │ Bridge   │ │ Ops      │ │ Render   │ │  Dispatcher       │  │
│  └────┬─────┘ └────┬─────┘ └──────────┘ └───────────────────┘  │
└───────┼─────────────┼──────────────────────────────────────────┘
        │             │
┌───────▼─────────────▼──────────────────────────────────────────┐
│                     MCP 服务器层                                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │  State   │ │  Memory  │ │  Trace   │ │      Wiki         │  │
│  │  Server  │ │  Server  │ │  Server  │ │     Server        │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
└────────────────────────────────────────────────────────────────┘
        │
┌───────▼───────────────────────────────────────────────────────┐
│                    Rust 原生层                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │omx-explore│ │ omx-mux  │ │omx-rt-core│ │  omx-sparkshell  │  │
│  │(安全探索) │ │(tmux操作)│ │(运行时核心)│ │  (Shell执行)     │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
└────────────────────────────────────────────────────────────────┘
        │
┌───────▼───────────────────────────────────────────────────────┐
│                  外部依赖层                                     │
│  OpenAI Codex CLI ─── tmux ─── Git ─── Node.js 20+            │
└───────────────────────────────────────────────────────────────┘
```

---

## 3. 技术栈与依赖

### 运行时依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `@iarna/toml` | ^2.2.5 | TOML 配置文件解析（Codex config.toml） |
| `@modelcontextprotocol/sdk` | ^1.26.0 | MCP 协议 SDK，用于构建 MCP 服务器 |
| `zod` | ^4.3.6 | 运行时类型验证与 schema 定义 |

### 开发依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `typescript` | ^6.0.3 | TypeScript 编译器 |
| `@biomejs/biome` | ^2.4.4 | 代码 Lint 工具 |
| `@types/node` | ^25.5.0 | Node.js 类型定义 |
| `c8` | ^11.0.0 | 代码覆盖率工具 |

### Rust 依赖

| 依赖 | 用途 |
|------|------|
| `serde` / `serde_json` | 序列化/反序列化 |
| `fs2` | 文件锁（omx-runtime-core） |
| `libc` | 系统调用（omx-explore） |

### 外部系统依赖

| 依赖 | 用途 | 必需性 |
|------|------|--------|
| Node.js 20+ | 运行时环境 | 必需 |
| OpenAI Codex CLI | 代理执行引擎 | 必需 |
| tmux | 持久化终端会话管理 | 推荐（macOS/Linux） |
| Git | 版本控制与 worktree 管理 | 推荐 |

---

## 4. 目录结构

```
oh-my-codex/
├── src/                        # TypeScript 源码（主代码库）
│   ├── cli/                    # CLI 命令实现
│   ├── team/                   # 多代理团队编排
│   ├── hooks/                  # 钩子系统与事件处理
│   ├── runtime/                # 运行时桥接与状态管理
│   ├── mcp/                    # MCP 服务器实现
│   ├── hud/                    # HUD 状态显示
│   ├── config/                 # 配置生成与管理
│   ├── notifications/          # 多平台通知
│   ├── state/                  # 状态操作与工作流转换
│   ├── ralph/                  # Ralph 持久完成循环
│   ├── ralplan/                # Ralplan 计划运行时
│   ├── wiki/                   # Wiki 知识库
│   ├── adapt/                  # 适配器（OpenClaw/Hermes）
│   ├── catalog/                # 技能/代理目录
│   ├── agents/                 # 代理定义与配置
│   ├── planning/               # 计划工件管理
│   ├── pipeline/               # 管道编排
│   ├── question/               # 深度访谈问题系统
│   ├── visual/                 # 视觉验证
│   ├── imagegen/               # 图像生成续接
│   ├── sidecar/                # Sidecar 渲染
│   ├── session-history/        # 会话历史搜索
│   ├── subagents/              # 子代理追踪
│   ├── utils/                  # 通用工具函数
│   ├── verification/           # 验证逻辑
│   ├── scripts/                # 构建/部署脚本
│   ├── types/                  # 全局类型定义
│   └── index.ts                # 包入口
├── crates/                     # Rust 原生 crate
│   ├── omx-explore/            # 安全探索命令执行
│   ├── omx-mux/                # tmux 操作库
│   ├── omx-runtime-core/       # 运行时核心引擎
│   ├── omx-runtime/            # 运行时 CLI 工具
│   └── omx-sparkshell/         # Shell 执行与摘要
├── skills/                     # 35+ 工作流技能定义
├── prompts/                    # 30+ 代理提示词模板
├── templates/                  # 模板文件（AGENTS.md 等）
├── plugins/                    # Codex 插件布局
├── docs/                       # 项目文档
├── missions/                   # 任务定义与沙箱
├── playground/                 # 演示与实验
├── .github/                    # CI/CD 工作流
├── package.json                # Node.js 项目配置
├── Cargo.toml                  # Rust workspace 配置
├── tsconfig.json               # TypeScript 配置
└── biome.json                  # Biome lint 配置
```

---

## 5. 核心模块详解

### 5.1 CLI 模块

**路径**: `src/cli/`

CLI 模块是用户与 OMX 交互的主要入口，提供所有 `omx` 命令的实现。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [index.ts](src/cli/index.ts) | CLI 主入口，命令路由与分发，包含 `main()` 函数 |
| [omx.ts](src/cli/omx.ts) | CLI 启动器，加载编译后的 `dist/cli/index.js` 并执行 |
| [setup.ts](src/cli/setup.ts) | `omx setup` 命令，安装技能、代理、配置和钩子 |
| [ralph.ts](src/cli/ralph.ts) | `omx ralph` 命令，启动 Ralph 持久完成循环 |
| [team.ts](src/cli/team.ts) | `omx team` 命令，团队任务管理（启动/状态/恢复/关闭） |
| [explore.ts](src/cli/explore.ts) | `omx explore` 命令，只读仓库搜索 |
| [sparkshell.ts](src/cli/sparkshell.ts) | `omx sparkshell` 命令，Shell 原生检查与验证 |
| [doctor.ts](src/cli/doctor.ts) | `omx doctor` 命令，安装验证与诊断 |
| [state.ts](src/cli/state.ts) | `omx state` 命令，状态读写/清除/列表 |
| [autoresearch.ts](src/cli/autoresearch.ts) | `omx autoresearch` 命令（已弃用） |
| [hooks.ts](src/cli/hooks.ts) | `omx hooks` 命令，钩子管理 |
| [update.ts](src/cli/update.ts) | `omx update` 命令，检查并安装更新 |
| [ultragoal.ts](src/cli/ultragoal.ts) | `omx ultragoal` 命令，持久化目标管理 |
| [list.ts](src/cli/list.ts) | `omx list` 命令，列出可用技能/代理 |
| [agents.ts](src/cli/agents.ts) | `omx agents` 命令，代理管理 |
| [mcp-serve.ts](src/cli/mcp-serve.ts) | `omx mcp-serve` 命令，启动 MCP 服务器 |
| [constants.ts](src/cli/constants.ts) | CLI 常量定义（`MADMAX_FLAG`, `CODEX_BYPASS_FLAG` 等） |

#### 关键函数

```typescript
// src/cli/index.ts
export async function main(argv: string[]): Promise<void>
// CLI 主入口，解析命令行参数并路由到对应子命令

// src/cli/setup.ts
export async function setup(options: SetupOptions): Promise<void>
// 执行 OMX 安装设置，包括技能、代理、配置和钩子

// src/cli/ralph.ts
export async function ralphCommand(argv: string[]): Promise<void>
// 启动 Ralph 持久完成循环

// src/cli/team.ts
export async function teamCommand(argv: string[]): Promise<void>
// 团队任务管理命令
```

#### 常量

| 常量 | 值 | 用途 |
|------|------|------|
| `MADMAX_FLAG` | `--madmax` | 启用最大自主模式 |
| `CODEX_BYPASS_FLAG` | `--yolo` | 跳过确认提示 |
| `HIGH_REASONING_FLAG` | `--high` | 高推理模式 |
| `XHIGH_REASONING_FLAG` | `--xhigh` | 超高推理模式 |
| `SPARK_FLAG` | `--spark` | Spark 模式 |
| `CONFIG_FLAG` | `-C` | 配置路径 |

---

### 5.2 Team 模块

**路径**: `src/team/`

Team 模块是 OMX 最核心的编排模块，负责多代理团队的创建、调度、执行和生命周期管理。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [orchestrator.ts](src/team/orchestrator.ts) | 团队编排核心，定义生命周期阶段、状态转换、角色分配和阶段指令 |
| [runtime.ts](src/team/runtime.ts) | 团队运行时，状态管理、任务管理、消息传递、调度和工作区管理 |
| [state.ts](src/team/state.ts) | 团队状态结构定义，持久化操作（任务读写、邮件、调度请求） |
| [contracts.ts](src/team/contracts.ts) | 类型与常量定义中心（阶段、状态、事件类型） |
| [role-router.ts](src/team/role-router.ts) | 基于任务描述的代理角色路由，关键词启发式映射 |
| [delegation-policy.ts](src/team/delegation-policy.ts) | 任务委托策略，决定是否启用子代理委托 |
| [tmux-session.ts](src/team/tmux-session.ts) | tmux 会话管理，面板生命周期、工作区状态恢复 |
| [worker-bootstrap.ts](src/team/worker-bootstrap.ts) | Worker 启动过程，AGENTS.md 生成、Inbox 内容、身份文件管理 |
| [goal-workflow.ts](src/team/goal-workflow.ts) | 团队工作目标流程，渲染团队目标指令 |
| [phase-controller.ts](src/team/phase-controller.ts) | 阶段控制器，管理阶段切换和状态更新 |

#### 核心类型与常量

```typescript
// 团队任务状态
type TeamTaskStatus = 'pending' | 'blocked' | 'in_progress' | 'completed' | 'failed'

// 调度请求状态
type TeamDispatchRequestStatus = 'pending' | 'notified' | 'delivered' | 'failed'

// Worker 集成状态
type TeamWorkerIntegrationStatus =
  | 'idle' | 'integrated' | 'integration_failed'
  | 'cherry_pick_conflict' | 'rebase_conflict'

// 团队事件类型（30+ 种）
type TeamEventType =
  | 'task_completed' | 'task_failed' | 'worker_idle'
  | 'all_workers_idle' | 'shutdown_ack' | 'approval_decision'
  | 'worker_merge_conflict' | 'worker_rebase_conflict' | ...
```

#### 团队生命周期阶段

```
plan → prd → execute → verify → fix → completed
```

每个阶段有对应的代理角色和指令模板，阶段转换由编排器控制。

#### 关键函数

```typescript
// src/team/orchestrator.ts
export function getPhaseInstruction(phase: TeamPhase, context: PhaseContext): string
// 获取指定阶段的指令

export function getNextPhase(current: TeamPhase, outcome: PhaseOutcome): TeamPhase | null
// 根据当前阶段和结果确定下一阶段

// src/team/runtime.ts
export async function initializeTeamState(config: TeamConfig): Promise<TeamState>
// 初始化团队状态

export async function createTask(state: TeamState, task: TaskDefinition): Promise<string>
// 创建新任务

export async function dispatchTask(state: TeamState, taskId: string, workerId: string): Promise<void>
// 分发任务到 Worker

// src/team/role-router.ts
export function routeRole(taskDescription: string, availableRoles: string[]): string
// 基于任务描述路由到合适的代理角色
```

---

### 5.3 Hooks 模块

**路径**: `src/hooks/`

Hooks 模块是 OMX 的事件驱动核心，处理 Codex 生命周期事件并触发相应的工作流。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [session.ts](src/hooks/session.ts) | 会话生命周期管理，崩溃检测，结构化日志 |
| [triage-heuristic.ts](src/hooks/triage-heuristic.ts) | 提示分类引擎（PASS/LIGHT/HEAVY 三条路径） |
| [triage-state.ts](src/hooks/triage-state.ts) | 分类状态管理，会话范围状态读写 |
| [triage-config.ts](src/hooks/triage-config.ts) | 分类配置定义 |
| [prompt-guidance-contract.ts](src/hooks/prompt-guidance-contract.ts) | 提示指导合约，确保提示内容符合框架 |
| [keyword-detector.ts](src/hooks/keyword-detector.ts) | 关键词检测，用于触发特定工作流 |
| [keyword-registry.ts](src/hooks/keyword-registry.ts) | 关键词注册表 |
| [codebase-map.ts](src/hooks/codebase-map.ts) | 代码库映射 |
| [explore-routing.ts](src/hooks/explore-routing.ts) | Explore 路由逻辑 |
| [task-size-detector.ts](src/hooks/task-size-detector.ts) | 任务大小检测 |
| [agents-overlay.ts](src/hooks/agents-overlay.ts) | 代理覆盖层，会话模型指令管理 |

#### 扩展性子系统

**路径**: `src/hooks/extensibility/`

| 文件 | 职责 |
|------|------|
| [types.ts](src/hooks/extensibility/types.ts) | 钩子扩展系统类型定义 |
| [events.ts](src/hooks/extensibility/events.ts) | 事件定义 |
| [loader.ts](src/hooks/extensibility/loader.ts) | 插件加载器 |
| [dispatcher.ts](src/hooks/extensibility/dispatcher.ts) | 事件分发器，子进程执行钩子插件 |
| [sdk.ts](src/hooks/extensibility/sdk.ts) | 插件 SDK |
| [runtime.ts](src/hooks/extensibility/runtime.ts) | 运行时管理 |
| [plugin-runner.ts](src/hooks/extensibility/plugin-runner.ts) | 插件运行器 |

#### 核心类型

```typescript
// 钩子事件名称
type HookEventName =
  | 'session-start' | 'stop' | 'session-end' | 'session-idle'
  | 'turn-complete' | 'blocked' | 'run.heartbeat'
  | 'run.blocked_on_user' | 'run.blocked_on_system'
  | 'finished' | 'failed' | 'worker.assigned' | 'worker.stalled'
  | 'pr-created' | 'test-started' | 'test-finished' | 'test-failed'
  | 'handoff-needed' | 'needs-input' | 'pre-tool-use' | 'post-tool-use'

// 钩子事件信封
interface HookEventEnvelope {
  schema_version: HookSchemaVersion;
  event: HookEventName;
  timestamp: string;
  source: HookEventSource;
  context: Record<string, unknown>;
  session_id?: string;
  mode?: string;
}

// 提示分类路径
type TriagePath = 'PASS' | 'LIGHT' | 'HEAVY'
// PASS: 简单确认/模糊短提示
// LIGHT: 单代理目的地
// HEAVY: 自动驾驶
```

---

### 5.4 Runtime 模块

**路径**: `src/runtime/`

Runtime 模块作为 TypeScript 与 Rust 运行时之间的桥接层，管理运行循环和状态。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [bridge.ts](src/runtime/bridge.ts) | TS-Rust 运行时桥接，命令执行、状态读取、桥接初始化 |
| [run-loop.ts](src/runtime/run-loop.ts) | 运行循环控制，`runUntilTerminal` 核心函数 |
| [run-state.ts](src/runtime/run-state.ts) | 运行状态管理，从模式状态派生运行结果 |
| [run-outcome.ts](src/runtime/run-outcome.ts) | 运行结果定义（终端/非终端），状态验证与分类 |
| [process-tree.ts](src/runtime/process-tree.ts) | 进程树管理 |
| [terminal-lifecycle.ts](src/runtime/terminal-lifecycle.ts) | 终端生命周期标准化 |

#### 关键函数

```typescript
// src/runtime/bridge.ts
export async function initBridge(cwd: string): Promise<void>
// 初始化 TS-Rust 运行时桥接

export async function bridgeExecuteCommand(command: string): Promise<BridgeResult>
// 通过桥接执行命令

// src/runtime/run-loop.ts
export async function runUntilTerminal(
  state: RunState,
  iterator: RunLoopIterator
): Promise<TerminalResult>
// 运行循环直到达到终端状态

// src/runtime/run-outcome.ts
export function classifyRunOutcome(state: RunState): RunOutcome
// 分类运行结果为终端或非终端
```

---

### 5.5 MCP 模块

**路径**: `src/mcp/`

MCP (Model Context Protocol) 模块提供多个 MCP 服务器，为 Codex 提供结构化的工具接口。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [bootstrap.ts](src/mcp/bootstrap.ts) | MCP 服务器启动与生命周期管理，自动启动、重复检测、信号处理 |
| [state-server.ts](src/mcp/state-server.ts) | 状态 MCP 服务器，提供状态读写/清除/列表工具 |
| [memory-server.ts](src/mcp/memory-server.ts) | 记忆 MCP 服务器，项目记忆和会话记事本 |
| [trace-server.ts](src/mcp/trace-server.ts) | 跟踪 MCP 服务器，日志时间线和摘要 |
| [wiki-server.ts](src/mcp/wiki-server.ts) | Wiki MCP 服务器，知识库操作 |
| [code-intel-server.ts](src/mcp/code-intel-server.ts) | 代码智能 MCP 服务器 |
| [state-paths.ts](src/mcp/state-paths.ts) | 状态路径解析 |
| [memory-validation.ts](src/mcp/memory-validation.ts) | 记忆验证逻辑 |
| [lifecycle-telemetry.ts](src/mcp/lifecycle-telemetry.ts) | 生命周期遥测 |

#### MCP 服务器功能

| 服务器 | 工具 | 用途 |
|--------|------|------|
| State Server | read/write/clear/list | 模式状态管理（autopilot, autoresearch, team 等） |
| Memory Server | read/write/add_note/add_instruction | 项目记忆持久化 |
| Memory Server | notepad_read/write/prune/stats | 会话记事本 |
| Trace Server | timeline/summary | 日志时间线与摘要 |
| Wiki Server | inject/query/lint/add/list/read/delete/refresh | 知识库管理 |
| Code Intel Server | search/definitions/references | 代码智能搜索 |

#### 关键函数

```typescript
// src/mcp/bootstrap.ts
export async function autoStartStdioMcpServer(): Promise<void>
// 自动启动 MCP 服务器（stdio 模式）

// src/mcp/state-server.ts
export function createStateServer(): McpServer
// 创建状态 MCP 服务器实例

// src/mcp/wiki-server.ts
export function handleWikiToolCall(name: string, args: unknown): Promise<ToolResult>
// 处理 Wiki 工具调用
```

---

### 5.6 HUD 模块

**路径**: `src/hud/`

HUD (Heads-Up Display) 模块提供实时状态显示界面。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [index.ts](src/hud/index.ts) | HUD 主入口，命令行参数解析、watch 模式、JSON 输出 |
| [render.ts](src/hud/render.ts) | 渲染引擎，将状态上下文转换为 ANSI 格式化输出 |
| [state.ts](src/hud/state.ts) | 状态读取，构建渲染所需的状态上下文 |
| [authority.ts](src/hud/authority.ts) | 权限管理，触发后台检查和更新 |
| [tmux.ts](src/hud/tmux.ts) | tmux 集成 |
| [types.ts](src/hud/types.ts) | HUD 类型定义 |
| [constants.ts](src/hud/constants.ts) | HUD 常量 |
| [colors.ts](src/hud/colors.ts) | 颜色方案 |
| [reconcile.ts](src/hud/reconcile.ts) | 状态协调 |

#### HUD 预设

| 预设 | 用途 |
|------|------|
| minimal | 最小化显示 |
| focus | 焦点模式 |
| full | 完整状态显示 |

---

### 5.7 Config 模块

**路径**: `src/config/`

Config 模块负责 OMX 和 Codex 的配置生成与管理。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [generator.ts](src/config/generator.ts) | 配置生成器，生成/合并 features、MCP 服务器、环境变量等 |
| [models.ts](src/config/models.ts) | 模型配置，默认模型、环境变量覆盖、代理模型配置 |
| [codex-hooks.ts](src/config/codex-hooks.ts) | Codex Hooks 配置管理，钩子启用/状态/命令生成 |
| [mcp-registry.ts](src/config/mcp-registry.ts) | MCP 注册表，加载和管理 MCP 服务器配置 |
| [codex-feature-flags.ts](src/config/codex-feature-flags.ts) | Codex 功能标志管理 |
| [commit-lore-guard.ts](src/config/commit-lore-guard.ts) | 提交信息保护 |
| [omx-first-party-mcp.ts](src/config/omx-first-party-mcp.ts) | OMX 第一方 MCP 服务器定义 |

#### 关键函数

```typescript
// src/config/generator.ts
export async function mergeConfig(options: MergeConfigOptions): Promise<MergeConfigResult>
// 合并配置文件

export async function generateConfig(cwd: string, options: GenerateOptions): Promise<void>
// 生成配置文件

// src/config/models.ts
export function resolveModelConfig(env: NodeJS.ProcessEnv): ModelConfig
// 解析模型配置

// src/config/codex-hooks.ts
export function generateHookCommands(cwd: string): HookCommands
// 生成钩子命令
```

---

### 5.8 Notifications 模块

**路径**: `src/notifications/`

Notifications 模块提供多平台生命周期通知功能。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [index.ts](src/notifications/index.ts) | 公共 API，`notifyLifecycle` 函数 |
| [dispatcher.ts](src/notifications/dispatcher.ts) | 通知分发器，向 Discord/Telegram/Slack/Webhook 发送通知 |
| [notifier.ts](src/notifications/notifier.ts) | 旧版通知系统，桌面/Discord/Telegram 通知 |
| [config.ts](src/notifications/config.ts) | 通知配置管理 |
| [formatter.ts](src/notifications/formatter.ts) | 通知格式化 |
| [template-engine.ts](src/notifications/template-engine.ts) | 模板引擎 |
| [http-client.ts](src/notifications/http-client.ts) | HTTP 客户端 |
| [tmux.ts](src/notifications/tmux.ts) | tmux 集成通知 |
| [tmux-detector.ts](src/notifications/tmux-detector.ts) | tmux 环境检测 |
| [session-registry.ts](src/notifications/session-registry.ts) | 会话注册表 |
| [session-status.ts](src/notifications/session-status.ts) | 会话状态管理 |
| [dispatch-cooldown.ts](src/notifications/dispatch-cooldown.ts) | 分发冷却 |
| [idle-cooldown.ts](src/notifications/idle-cooldown.ts) | 空闲冷却 |
| [lifecycle-dedupe.ts](src/notifications/lifecycle-dedupe.ts) | 生命周期去重 |
| [reply-listener.ts](src/notifications/reply-listener.ts) | 回复监听 |

#### 支持的通知平台

| 平台 | 方式 |
|------|------|
| Discord | Webhook |
| Telegram | Bot API |
| Slack | Webhook |
| 自定义 | HTTP Webhook |
| 桌面 | 系统通知 |

---

### 5.9 State 模块

**路径**: `src/state/`

State 模块管理 OMX 的所有持久化状态，包括模式状态和工作流转换。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [operations.ts](src/state/operations.ts) | 状态操作核心，`executeStateOperation` 处理所有状态请求 |
| [paths.ts](src/state/paths.ts) | 状态路径类型定义，`.omx/state/` 目录访问 |
| [workflow-transition.ts](src/state/workflow-transition.ts) | 工作流转换，`evaluateWorkflowTransition` 检查转换合法性 |
| [workflow-transition-reconcile.ts](src/state/workflow-transition-reconcile.ts) | 工作流转换协调 |
| [mode-state-context.ts](src/state/mode-state-context.ts) | 模式状态上下文 |
| [skill-active.ts](src/state/skill-active.ts) | 技能活跃状态管理 |

#### 状态存储路径

```
.omx/
├── state/
│   ├── autopilot-state.json
│   ├── autoresearch-state.json
│   ├── team-state.json
│   ├── ralph-state.json
│   └── ...
├── logs/
├── memory/
└── plans/
```

#### 关键函数

```typescript
// src/state/operations.ts
export async function executeStateOperation(
  operation: StateOperation,
  mode: string,
  data?: unknown
): Promise<StateOperationResult>
// 执行状态操作（读写/清除/列表）

// src/state/workflow-transition.ts
export function evaluateWorkflowTransition(
  currentMode: string,
  targetMode: string
): WorkflowTransitionResult
// 评估工作流模式转换是否允许
```

---

### 5.10 Ralph 模块

**路径**: `src/ralph/`

Ralph 模块实现持久完成循环，是 OMX 推荐工作流中的核心执行模式之一。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [contract.ts](src/ralph/contract.ts) | Ralph 合约定义，命令/响应/类型 |
| [persistence.ts](src/ralph/persistence.ts) | Ralph 持久化，会话管理/状态/活动跟踪 |
| [completion-audit.ts](src/ralph/completion-audit.ts) | 完成审计，验证 Ralph 是否真正完成 |

#### Ralph 工作流

```
启动 → 执行任务 → 审计完成状态 → 如果未完成则继续 → 完成
```

---

### 5.11 Wiki 模块

**路径**: `src/wiki/`

Wiki 模块提供项目知识库功能，以 Markdown 优先、搜索优先的方式管理项目知识。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [index.ts](src/wiki/index.ts) | 公共 API，导出所有 Wiki 操作函数 |
| [storage.ts](src/wiki/storage.ts) | 存储层，文件 I/O、索引构建、锁机制 |
| [ingest.ts](src/wiki/ingest.ts) | 知识注入 |
| [query.ts](src/wiki/query.ts) | 知识查询 |
| [lint.ts](src/wiki/lint.ts) | Wiki 内容校验 |
| [lifecycle.ts](src/wiki/lifecycle.ts) | 生命周期管理 |
| [types.ts](src/wiki/types.ts) | 类型定义 |

#### Wiki 数据存储

```
omx_wiki/           # Wiki 数据目录（项目根目录下）
├── pages/          # Wiki 页面（Markdown）
├── index.json      # 搜索索引
└── meta.json       # 元数据
```

---

### 5.12 Adapt 模块

**路径**: `src/adapt/`

Adapt 模块提供与外部系统（OpenClaw、Hermes）的适配集成。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [index.ts](src/adapt/index.ts) | 适配器主入口，初始化/探查/状态报告 |
| [contracts.ts](src/adapt/contracts.ts) | 适配器合约定义（`AdaptEnvelope`, `AdaptProbeReport` 等） |
| [openclaw.ts](src/adapt/openclaw.ts) | OpenClaw 适配器实现 |
| [hermes.ts](src/adapt/hermes.ts) | Hermes 适配器实现 |
| [registry.ts](src/adapt/registry.ts) | 适配器注册表 |
| [paths.ts](src/adapt/paths.ts) | 适配器路径管理 |

---

### 5.13 Catalog 模块

**路径**: `src/catalog/`

Catalog 模块管理 OMX 的技能和代理目录。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [manifest.json](src/catalog/manifest.json) | 目录清单，定义所有可用技能和代理 |
| [schema.ts](src/catalog/schema.ts) | 清单 Schema 验证 |
| [reader.ts](src/catalog/reader.ts) | 目录读取器 |
| [installable.ts](src/catalog/installable.ts) | 安装状态管理 |
| [skill-mirror.ts](src/catalog/skill-mirror.ts) | 技能镜像同步 |

---

### 5.14 Agents 模块

**路径**: `src/agents/`

Agents 模块定义和管理 OMX 的代理系统。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [definitions.ts](src/agents/definitions.ts) | 代理定义，每个代理的详细配置（名称、描述、运行参数） |
| [native-config.ts](src/agents/native-config.ts) | 原生代理配置管理，生成 Agent TOML 文件 |
| [policy.ts](src/agents/policy.ts) | 代理策略定义 |

#### 代理类型

OMX 提供 30+ 专业代理，包括：
- **执行类**: executor, team-executor, build-fixer, debugger
- **分析类**: analyst, researcher, code-reviewer, security-reviewer
- **规划类**: planner, architect, product-manager
- **质量类**: qa-tester, quality-reviewer, verifier
- **设计类**: designer, ux-researcher
- **运维类**: git-master, dependency-expert

---

### 5.15 Planning 模块

**路径**: `src/planning/`

Planning 模块管理任务计划和工件的生成。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [artifacts.ts](src/planning/artifacts.ts) | 计划工件生成与管理 |
| [artifact-names.ts](src/planning/artifact-names.ts) | 工件命名约定 |
| [context-pack-status.ts](src/planning/context-pack-status.ts) | 上下文包状态 |
| [markdown-structure.ts](src/planning/markdown-structure.ts) | Markdown 结构工具 |

---

### 5.16 Pipeline 模块

**路径**: `src/pipeline/`

Pipeline 模块协调处理管道的各阶段执行。

#### 关键文件

| 文件 | 职责 |
|------|------|
| [index.ts](src/pipeline/index.ts) | 管道入口 |
| [orchestrator.ts](src/pipeline/orchestrator.ts) | 管道编排器，协调获取/处理/执行 |
| [review-verdict.ts](src/pipeline/review-verdict.ts) | 审查裁决 |
| [types.ts](src/pipeline/types.ts) | 管道类型定义 |

---

## 6. Rust Crates 详解

### 6.1 omx-explore

**路径**: `crates/omx-explore/`

安全的只读探索命令执行器，用于 `omx explore` 功能的后端。

| 项目 | 说明 |
|------|------|
| 类型 | 二进制可执行文件 |
| 依赖 | `libc` |
| 用途 | 在安全沙箱中执行只读 shell 命令 |

#### 核心功能

- 命令执行与超时控制
- 安全限制（allowlist 机制）
- 只读文件系统访问

---

### 6.2 omx-mux

**路径**: `crates/omx-mux/`

tmux 操作库，提供 Rust 层面的 tmux 会话管理。

| 项目 | 说明 |
|------|------|
| 类型 | 库 (lib) |
| 依赖 | `serde`, `serde_json` |
| 用途 | tmux 操作的 Rust 绑定 |

#### 核心模块

| 模块 | 职责 |
|------|------|
| [lib.rs](crates/omx-mux/src/lib.rs) | 库入口，导出类型和接口 |
| [tmux.rs](crates/omx-mux/src/tmux.rs) | tmux 操作实现：发送输入、捕获输出、检查连接、管理会话 |
| [types.rs](crates/omx-mux/src/types.rs) | 类型定义：操作、目标、结果和错误类型 |

#### 核心类型

```rust
// Mux 操作类型
enum MuxOperation {
    SendKeys, CapturePane, CheckConnection,
    CreateSession, KillSession, ListSessions, ...
}

// Mux 操作目标
enum MuxTarget {
    Pane(String), Session(String), Window(String),
}

// Mux 操作结果
enum MuxResult {
    Success(String), Error(MuxError), ...
}
```

---

### 6.3 omx-runtime-core

**路径**: `crates/omx-runtime-core/`

运行时核心引擎，提供命令处理、状态管理和快照功能。

| 项目 | 说明 |
|------|------|
| 类型 | 库 (lib) |
| 依赖 | `fs2`, `serde`, `serde_json` |
| 用途 | 运行时状态引擎核心 |

#### 核心模块

| 模块 | 职责 |
|------|------|
| [lib.rs](crates/omx-runtime-core/src/lib.rs) | 核心结构体和枚举定义（Authority, Dispatch, Mailbox, Replay, RuntimeSnapshot） |
| [engine.rs](crates/omx-runtime-core/src/engine.rs) | 运行时引擎实现，处理命令、更新状态、维护快照 |
| [dispatch.rs](crates/omx-runtime-core/src/dispatch.rs) | 调度管理，任务分发与状态变更（Pending→Notified→Delivered→Failed） |
| [authority.rs](crates/omx-runtime-core/src/authority.rs) | 权限管理，访问权限授予与续期 |
| [mailbox.rs](crates/omx-runtime-core/src/mailbox.rs) | 邮箱系统，消息存储与处理 |
| [replay.rs](crates/omx-runtime-core/src/replay.rs) | 事件重播，恢复系统状态 |

#### 核心结构

```rust
struct RuntimeEngine {
    authority: Authority,    // 权限管理
    dispatch: Dispatch,      // 调度管理
    mailbox: Mailbox,        // 邮箱系统
    snapshot: RuntimeSnapshot, // 运行时快照
}

enum DispatchStatus {
    Pending, Notified, Delivered, Failed
}

struct Authority {
    granted: bool,
    expires_at: Option<Instant>,
}
```

---

### 6.4 omx-runtime

**路径**: `crates/omx-runtime/`

运行时 CLI 工具，管理运行时状态并提供命令执行功能。

| 项目 | 说明 |
|------|------|
| 类型 | 二进制可执行文件 |
| 依赖 | `omx-mux`, `omx-runtime-core` |
| 用途 | 运行时状态管理的命令行接口 |

#### 功能

- 运行时状态查询与更新
- 命令执行代理
- 与 omx-runtime-core 引擎交互

---

### 6.5 omx-sparkshell

**路径**: `crates/omx-sparkshell/`

Shell 执行与摘要工具，用于 `omx sparkshell` 功能的后端。

| 项目 | 说明 |
|------|------|
| 类型 | 二进制可执行文件 |
| 依赖 | `omx-mux` |
| 用途 | Shell 命令执行与输出摘要 |

#### 核心模块

| 模块 | 职责 |
|------|------|
| [main.rs](crates/omx-sparkshell/src/main.rs) | 主入口，命令行参数解析与执行路由 |
| [exec.rs](crates/omx-sparkshell/src/exec.rs) | Shell 命令执行与结果返回 |
| [codex_bridge.rs](crates/omx-sparkshell/src/codex_bridge.rs) | Codex 交互桥接，将输出总结为结构化摘要 |
| [prompt.rs](crates/omx-sparkshell/src/prompt.rs) | 提示词管理 |
| [threshold.rs](crates/omx-sparkshell/src/threshold.rs) | 阈值配置（决定何时摘要） |
| [error.rs](crates/omx-sparkshell/src/error.rs) | 错误类型定义 |
| [test_support.rs](crates/omx-sparkshell/src/test_support.rs) | 测试支持 |

#### 工作流程

```
输入命令 → 执行 Shell 命令 → 检查输出行数
  → 行数低于阈值：直接返回原始输出
  → 行数高于阈值：通过 codex_bridge 生成结构化摘要
```

---

## 7. Skills 与 Prompts 体系

### Skills 体系

**路径**: `skills/`

OMX 提供 35+ 工作流技能，每个技能由一个 `SKILL.md` 文件定义。

#### 核心技能

| 技能 | 用途 |
|------|------|
| `deep-interview` | 需求澄清与深度访谈 |
| `ralplan` | 计划审批与权衡分析 |
| `ralph` | 持久完成循环 |
| `team` | 多代理团队协调执行 |
| `ultragoal` | 持久化目标管理 |
| `autoresearch` | 自动研究 |
| `autopilot` | 自动驾驶模式 |
| `plan` | 任务规划 |
| `review` | 代码审查 |
| `code-review` | 代码审查（专用） |
| `security-review` | 安全审查 |
| `build-fix` | 构建修复 |
| `tdd` | 测试驱动开发 |
| `swarm` | 群体智能 |
| `explore` | 仓库探索 |
| `wiki` | 知识库管理 |
| `doctor` | 诊断检查 |
| `git-master` | Git 操作 |
| `help` | 帮助信息 |

### Prompts 体系

**路径**: `prompts/`

OMX 提供 30+ 代理提示词模板，每个文件定义一个专业代理角色。

#### 代理角色分类

| 类别 | 代理 |
|------|------|
| 执行 | executor, team-executor, build-fixer, debugger |
| 分析 | analyst, researcher, code-reviewer, security-reviewer |
| 规划 | planner, architect, product-manager |
| 质量 | qa-tester, quality-reviewer, quality-strategist, verifier |
| 设计 | designer, ux-researcher, information-architect |
| 运维 | git-master, dependency-expert |
| 产品 | product-analyst, vision |
| 写作 | writer, critic, style-reviewer |
| 性能 | performance-reviewer |
| 简化 | code-simplifier |
| 编排 | team-orchestrator |

---

## 8. 模块间依赖关系

### 核心依赖图

```
CLI ──→ Team ──→ Runtime ──→ Rust Crates
  │        │         │
  │        ├──→ State ──→ MCP State Server
  │        │
  │        ├──→ Hooks ──→ Prompt Guidance
  │        │         │
  │        │         ├──→ Notifications
  │        │         │
  │        │         └──→ Extensibility (Plugins)
  │        │
  │        └──→ Tmux Session
  │
  ├──→ Ralph ──→ State ──→ Persistence
  │
  ├──→ Config ──→ Codex Hooks ──→ Hooks Engine
  │         │
  │         └──→ MCP Registry ──→ MCP Servers
  │
  ├──→ HUD ──→ State ──→ Render
  │
  ├──→ Catalog ──→ Skills/Prompts
  │
  ├──→ Wiki ──→ Storage ──→ MCP Wiki Server
  │
  └──→ Adapt ──→ OpenClaw/Hermes
```

### 关键依赖关系

| 上游模块 | 下游模块 | 依赖方式 |
|----------|----------|----------|
| CLI | Team | 命令路由 |
| CLI | Ralph | 命令路由 |
| CLI | Config | 配置管理 |
| CLI | HUD | 状态显示 |
| Team | Runtime | 运行时桥接 |
| Team | State | 状态持久化 |
| Team | Hooks | 事件处理 |
| Team | Notifications | 通知发送 |
| Hooks | Notifications | 生命周期通知 |
| Hooks | Extensibility | 插件系统 |
| Runtime | Rust Crates | 原生桥接 |
| MCP | State | 状态服务 |
| Config | MCP Registry | MCP 配置 |
| Wiki | MCP Wiki Server | 知识库服务 |

---

## 9. 数据流与状态管理

### 状态存储架构

```
.omx/                              # OMX 项目根目录
├── state/                         # 状态文件
│   ├── autopilot-state.json       # 自动驾驶模式状态
│   ├── autoresearch-state.json    # 自动研究模式状态
│   ├── team-state.json            # 团队模式状态
│   ├── ralph-state.json           # Ralph 模式状态
│   └── {mode}-state.json          # 其他模式状态
├── logs/                          # JSONL 日志文件
│   └── {session-id}.jsonl
├── memory/                        # 项目记忆
│   └── project-memory.json
├── plans/                         # 计划工件
│   └── {plan-id}.md
├── notepad/                       # 会话记事本
│   └── {session-id}.json
└── ultragoal/                     # 持久化目标
    └── {goal-id}.json
```

### 工作流状态转换

```
idle → deep-interview → ralplan → ralph → completed
                                  ↘ team  → completed

工作流转换规则（由 workflow-transition.ts 控制）：
- 同模式可重入
- 部分模式间可自动转换
- 终端模式不可自动转换
```

### 事件流

```
Codex CLI 事件
    │
    ▼
Hooks Engine (session-start, turn-complete, session-idle, ...)
    │
    ├──→ Triage Heuristic (PASS / LIGHT / HEAVY)
    │
    ├──→ Prompt Guidance Contract (注入指导)
    │
    ├──→ Notifications (生命周期通知)
    │
    ├──→ Team Dispatch (团队事件分发)
    │
    └──→ Extensibility (插件事件)
```

---

## 10. 构建与运行

### 环境要求

- Node.js 20+
- Rust 1.73+（编译 Rust crates）
- tmux（推荐，macOS/Linux）

### 安装

```bash
# 全局安装
npm install -g @openai/codex oh-my-codex

# 安装后设置
omx setup

# 诊断检查
omx doctor

# 执行冒烟测试
codex login status
omx exec --skip-git-repo-check -C . "Reply with exactly OMX-EXEC-OK"
```

### 构建

```bash
# TypeScript 编译
npm run build

# Rust crates 编译
cargo build

# 完整构建（TypeScript + Rust）
npm run build:full

# 开发模式（TypeScript watch）
npm run dev
```

### 运行

```bash
# 推荐启动方式
omx --madmax --high

# 直接模式（无 tmux/HUD 管理）
omx --direct --yolo

# 环境变量控制启动策略
OMX_LAUNCH_POLICY=direct|tmux|detached-tmux|auto omx --yolo
```

### 核心命令

| 命令 | 用途 |
|------|------|
| `omx setup` | 安装技能、代理、配置和钩子 |
| `omx doctor` | 诊断安装问题 |
| `omx update` | 检查并安装更新 |
| `omx team` | 团队任务管理 |
| `omx ralph` | Ralph 持久完成循环 |
| `omx explore` | 只读仓库搜索 |
| `omx sparkshell` | Shell 原生检查 |
| `omx state` | 状态管理 |
| `omx hud` | HUD 状态显示 |
| `omx wiki` | Wiki 知识库操作 |
| `omx list` | 列出可用技能/代理 |
| `omx agents` | 代理管理 |
| `omx hooks` | 钩子管理 |
| `omx mcp-serve` | 启动 MCP 服务器 |
| `omx cancel` | 取消当前操作 |
| `omx uninstall` | 卸载 OMX |

---

## 11. 测试体系

### 测试框架

- **Node.js 测试**: 使用 Node.js 内置测试运行器 (`node --test`)
- **Rust 测试**: 使用 Cargo 内置测试框架 (`cargo test`)
- **覆盖率**: 使用 `c8` 覆盖率工具

### 测试命令

```bash
# 完整测试
npm test

# 仅 TypeScript 测试
npm run test:node

# 仅 Rust 测试
cargo test

# 团队关键路径覆盖率
npm run coverage:team-critical

# 全量 TypeScript 覆盖率
npm run coverage:ts:full

# 特定模块测试
npm run test:explore
npm run test:team:cross-rebase-smoke
npm run test:ralph-persistence:compiled
```

### 测试文件组织

测试文件与源码同目录，放在 `__tests__/` 子目录中：

```
src/
├── cli/__tests__/
├── hooks/__tests__/
├── mcp/__tests__/
├── notifications/__tests__/
├── runtime/__tests__/
├── team/__tests__/ (隐含)
├── verification/__tests__/
└── wiki/__tests__/ (隐含)
```

### 测试分类

| 类别 | 示例 | 覆盖范围 |
|------|------|----------|
| 合约测试 | `*-contract.test.ts` | 模块间接口契约 |
| 集成测试 | `*.test.ts` | 功能集成验证 |
| 冒烟测试 | `smoke-*.ts` | 基本功能验证 |
| 回归测试 | `*-regression-*.test.ts` | 已修复 Bug 回归 |
| 门控测试 | `*-gate.test.ts` | 发布就绪门控 |

---

## 12. CI/CD 流程

### GitHub Actions 工作流

| 工作流 | 文件 | 用途 |
|--------|------|------|
| CI | `.github/workflows/ci.yml` | 持续集成（构建+测试） |
| PR Check | `.github/workflows/pr-check.yml` | PR 检查 |
| Release | `.github/workflows/release.yml` | 发布流程 |
| Dev Merge Issue Close | `.github/workflows/dev-merge-issue-close.yml` | 开发分支合并后自动关闭 Issue |

### 代码质量

- **Lint**: `biome lint src`（Biome Linter）
- **类型检查**: `tsc`（TypeScript 严格模式）
- **未使用检查**: `npm run check:no-unused`
- **目录文档同步**: `npm run generate-catalog-docs --check`
- **插件边界验证**: `npm run verify:plugin-bundle`
- **原生代理验证**: `npm run verify:native-agents`

### 发布流程

1. 版本号同步更新（`package.json` + `Cargo.toml`）
2. 运行完整测试套件
3. 构建所有产物（TypeScript + Rust）
4. 验证插件边界和原生代理
5. 生成发布说明
6. npm 发布 + GitHub Release

---

## 附录：关键设计决策

### 1. 为什么同时使用 TypeScript 和 Rust？

- **TypeScript**: 处理高层编排逻辑、配置管理、MCP 服务器和 CLI，利用 Node.js 生态和 Codex CLI 的集成
- **Rust**: 处理性能敏感的操作（tmux 管理、安全命令执行、运行时状态引擎），提供更低的延迟和更好的安全性

### 2. 为什么选择 MCP 协议？

MCP (Model Context Protocol) 是 Codex CLI 的标准工具接口协议。通过 MCP 服务器，OMX 可以将状态管理、记忆、跟踪和 Wiki 功能作为结构化工具暴露给 Codex，实现无缝集成。

### 3. 为什么使用 `.omx/` 目录？

`.omx/` 目录是 OMX 的项目级状态存储根，遵循"项目本地优先"原则：
- 状态与项目绑定，不污染全局
- 可通过 `.gitignore` 排除
- 支持多项目并行

### 4. 为什么 Hooks 系统需要扩展性？

Hooks 系统是 OMX 的事件驱动核心，通过插件扩展性：
- 支持第三方集成（OpenClaw、Hermes 等）
- 允许用户自定义工作流
- 保持核心逻辑的稳定性

### 5. 工作流模式转换的设计

工作流模式转换（`workflow-transition.ts`）确保：
- 模式间转换是有序的，不会出现状态混乱
- 终端模式（completed/failed）不可自动转换
- 重叠模式有明确的优先级

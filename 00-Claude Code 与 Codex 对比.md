
## 前言

如果你已经用过 Claude Code，现在想了解 Codex；或者你在 Claude Code 和 Codex 之间犹豫不知道先学哪个——这篇文章就是为你准备的。

Claude Code 和 Codex 是当前最主流的两款终端 AI 编程助手，分别来自 Anthropic 和 OpenAI。它们解决的核心问题相同：**让开发者在终端里用自然语言驱动 AI 读代码、改代码、跑命令**。但两者在设计哲学、技术实现、生态策略上各有侧重。

本文不做"谁更好"的评判——工具好不好，取决于你的使用场景和工作流。我们只做客观对比，帮你快速建立对两款工具的整体认知，带着清晰的预期进入后续的学习。

> 这个领域变化很快，具体功能的差异请以各自官方文档为准。

## 一句话定位

先用一句话概括两者的定位差异：

- **Claude Code**：Anthropic 出品，闭源产品，强调安全可控和深度集成，走的是"全家桶"路线。
- **Codex CLI**：OpenAI 出品，开源项目（Rust 编写），强调轻量高性能和开放生态，走的是"瑞士军刀"路线。

两者都能在终端里对话、读写代码、执行命令、操作 Git，核心体验非常相似。差异主要体现在底层模型、权限机制、扩展方式和生态集成上。

## 核心对比

### 基本信息

| 对比维度 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 开发商 | Anthropic | OpenAI |
| 开源状态 | 闭源 | 开源（GitHub） |
| 实现语言 | Node.js | Rust |
| 安装方式 | 原生安装脚本 / Homebrew / WinGet | npm / Homebrew / 独立二进制 |
| 配置格式 | settings.json（三层结构） | config.toml（Profile 叠加） |
| 记忆文件 | CLAUDE.md + AGENTS.md | AGENTS.md |

### 模型支持

| 对比维度 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 默认模型 | Claude Sonnet（日常任务） | GPT-5.5（复杂编码任务） |
| 旗舰模型 | Claude Opus（复杂推理） | GPT-5.5（多步骤规划） |
| 轻量模型 | Claude Haiku（快速响应） | Spark（Cerebras 联合工程，极速推理） |
| 专用编码模型 | 无独立编码模型，通用模型直接使用 | GPT-5.3-Codex（编码优化） |
| 模型切换 | `/model` 命令或 `--model` 参数 | `/model` 命令或 `--model` 参数 |
| 推理强度调节 | `--effort` 参数（low/medium/high/max） | 推理级别动态调节 |

**差异点评**：Claude Code 的模型阵容以 Opus / Sonnet / Haiku 三档覆盖不同场景，不设独立编码模型。Codex 则有专门的 GPT-5.3-Codex 编码模型，另外 Spark 模型主打极速响应，是与芯片公司 Cerebras 联合优化的产物，这在响应速度上有独到优势。

### 权限与安全

| 对比维度 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 权限模式 | 多种模式：Default / Accept Edits / Plan / Auto / Don't Ask / Bypass | 三种模式：Auto（默认）/ Read-only / Full Access |
| 默认行为 | Default 模式，关键操作逐一确认 | Auto 模式，工作目录内自动执行 |
| 沙箱机制 | 依赖操作系统权限，无独立沙箱层 | 三级沙箱：read-only / workspace-write / danger-full-access |
| 沙箱实现 | — | macOS Seatbelt、Linux Landlock、Windows 原生沙箱 |
| 权限切换 | `Shift+Tab` 循环切换 | `/permissions` 命令 |

**差异点评**：这是两者差异最大的地方之一。Claude Code 提供了更多细粒度的权限模式（尤其是 Plan 模式，只规划不执行，适合大型重构前的方案评审），但没有独立的沙箱层。Codex 的权限模式更简洁，但它有一套独立的操作系统级沙箱机制，从底层限制文件读写和网络访问，安全边界更硬。

### 多端使用

| 使用方式 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 终端 CLI | ✅ | ✅ |
| VS Code 插件 | ✅ | ✅ |
| JetBrains 插件 | ✅ | — |
| 桌面应用 | ✅（Mac/Windows） | ✅（`codex app`） |
| Web 版 | ✅（claude.ai/code） | ✅（Codex Web） |
| 移动端 | ✅（Claude iOS App） | ✅（ChatGPT App） |

### 会话管理

| 对比维度 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 恢复会话 | `claude -c` / `claude -r <id>` | `codex resume` |
| 分叉会话 | `--fork-session` 参数 | `codex fork` 独立命令 |
| 侧边对话 | — | `/side`（临时对话，不污染主线程） |
| 会话归档 | 自动本地存储 | `/archive`（显式归档） |
| 会话命名 | `--name` / `/rename` | 支持 |

**差异点评**：Codex 的 `/side` 命令是一个亮点——开一个临时对话问个问题，不影响当前任务上下文。Claude Code 目前没有对应功能，你只能开一个新终端窗口来解决类似需求。

### 核心命令对比

| 功能 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 交互模式 | `claude` | `codex` |
| 非交互执行 | `claude -p "指令"` | `codex exec "指令"` |
| 云端任务 | `claude --remote` / Web 版 | `codex cloud exec` |
| 代码审查 | `/review` + UltraReview | `/review` |
| 规划模式 | Plan 权限模式（`Shift+Tab`） | `/plan` 斜杠命令 |
| MCP 管理 | `claude mcp` | `codex mcp` |
| 诊断排查 | `claude doctor`（暂无，手动排查） | `codex doctor` |
| 插件管理 | `claude plugin` | `codex plugin marketplace` |

### 扩展能力

| 对比维度 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| MCP 协议 | ✅ 完整支持 | ✅ 完整支持 |
| Hooks 钩子 | ✅ 生命周期钩子 | ✅ 生命周期钩子 |
| Skills 技能 | ✅ SKILL.md 自定义技能 | ✅ SKILL.md 自定义技能 |
| 插件系统 | ✅ 插件市场 | ✅ Plugin Marketplace |
| Agent SDK | ✅ 官方 Agent SDK | — |
| 子智能体 | ✅ Sub-agent + Worktree 隔离 | ✅ Subagent（最多 6 个并发） |

### 独特功能

以下是各自拥有、对方没有的特色功能：

**Claude Code 独有：**

| 功能 | 说明 |
| :--- | :--- |
| UltraReview | 多智能体云端代码审查，多维度并行分析 |
| Agent Teams | 多会话协同，任务分配与通信 |
| Worktree 隔离 | 子智能体在独立 Git 工作树中运行，互不干扰 |
| Agent SDK | 构建自定义智能体的官方开发套件 |
| Routines | 托管式定时任务，电脑关机也能运行 |
| Remote Control | 从手机/浏览器远程控制终端会话 |
| Channels | 接收 Telegram、Discord 等外部消息推送 |
| Chrome 集成 | 直接在浏览器中调试 Web 应用 |
| Plan 模式 | 只规划不执行的独立权限模式，适合方案评审 |

**Codex CLI 独有：**

| 功能 | 说明 |
| :--- | :--- |
| 内置图片生成 | 直接在终端生成图片（gpt-image-2），无需外部工具 |
| `/side` 侧边对话 | 临时会话，不污染当前上下文 |
| `/goal` 持久目标 | 设置贯穿整个会话的长期目标，AI 持续追踪 |
| Vim 模式 | `/vim` 切换 Vim 键绑定，Vim 用户的福音 |
| 操作系统级沙箱 | macOS Seatbelt / Linux Landlock 硬隔离 |
| `codex doctor` | 一键诊断安装和配置问题 |
| Best-of-N 云端 | `codex cloud exec --attempts 3` 多次尝试取最优 |
| Web 搜索缓存 | 默认使用预索引缓存，减少注入风险 |
| Remote TUI | 在另一台机器上远程使用终端界面 |

### 套餐与定价

| 对比维度 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 入门方案 | Free（有限额度） | ChatGPT Plus |
| 主力方案 | Pro（$20/月）/ Max（$100-200/月） | ChatGPT Pro（$200/月） |
| 团队方案 | Team | Business |
| 企业方案 | Enterprise | Enterprise |
| API 计费 | Anthropic Console 按量付费 | OpenAI API Key 按量付费 |

**差异点评**：两者都提供订阅制和 API 按量计费两种方式。Claude Code 的 Max 套餐分 $100 和 $200 两档，用量上限不同。具体定价经常调整，建议查阅各自官网获取最新信息。

## 概念映射速查表

如果你已经熟悉其中一款工具，这张表帮你快速找到另一款中的对应概念：

| 概念/功能 | Claude Code | Codex CLI |
| :--- | :--- | :--- |
| 记忆文件 | CLAUDE.md | AGENTS.md |
| 配置文件 | settings.json | config.toml |
| 非交互模式 | `claude -p` (print mode) | `codex exec` |
| 恢复会话 | `claude -c` / `claude -r` | `codex resume` |
| 分叉会话 | `--fork-session` | `codex fork` |
| 上下文压缩 | `/compact` | `/compact` |
| 附加文件 | 直接 @ 引用 | `/mention` 或 `@` |
| 代码审查 | `/review` / UltraReview | `/review` |
| 规划模式 | Plan 权限模式 | `/plan` 命令 |
| 后台运行 | `claude --bg` / Agent View | `codex cloud` |
| 定时任务 | `/schedule` / Routines | — |
| 子智能体 | Sub-agent（Agent tool） | Subagent（config.toml 配置） |
| 多目录支持 | `--add-dir` | `--add-dir` |
| 插件安装 | `claude plugin install` | `codex plugin marketplace` |

## 如何选择

不做排名，只说场景：

**更适合选 Claude Code 的场景：**

- 你需要多智能体协同（Agent Teams、Worktree 隔离）处理大型项目
- 你重视方案评审流程，Plan 模式的"只规划不执行"对你很重要
- 你想用 Agent SDK 构建自定义的 AI 工作流
- 你已经在 Anthropic 生态内（用 Claude API、Claude.ai）
- 你需要定时任务和远程控制能力

**更适合选 Codex CLI 的场景：**

- 你看重开源和社区生态，想自定义或贡献代码
- 你对沙箱安全有硬性要求，需要操作系统级隔离
- 你需要在终端内直接生成图片
- 你已经在 OpenAI 生态内（用 ChatGPT、GPT API）
- 你是 Vim 用户，Vim 模式对你有吸引力

**两者都适合的场景：**

- 日常编码、Bug 修复、代码审查、Git 操作
- 通过 MCP 协议集成第三方工具
- 用 Hooks 和 Skills 自定义工作流
- 非交互式脚本化运行和 CI/CD 集成

实际上，很多开发者是两个都用的——不同项目、不同场景选不同工具，这也是完全合理的做法。

## 结语

Claude Code 和 Codex CLI 是同一赛道上的两款优秀产品。它们解决的核心问题一致，大约 70% 的功能和概念是相通的。如果你掌握了其中一款，学另一款会非常快——核心是理解差异点，然后在实践中适应不同的操作习惯。

本系列后续的文章将从零开始，系统讲解 Codex CLI 的安装、使用和进阶技巧。不管你是从 Claude Code 转过来的，还是第一次接触终端 AI 编程助手，都能跟上节奏。

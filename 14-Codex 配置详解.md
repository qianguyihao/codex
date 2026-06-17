## 前言

一路学到这里，有个文件你应该已经打过不少交道了——**`config.toml`**。

- 讲[权限模式与沙箱](./08-Codex%20权限模式与沙箱.md)时，审批策略和沙箱模式配在它里面；
- 讲[Hooks 钩子](./10-Codex%20Hooks%20钩子.md)时，钩子的 TOML 格式写在它里面；
- 讲[记忆与 AGENTS.md](./07-Codex%20记忆与%20AGENTS.md)时，记忆系统的开关也在它里面；
- 甚至连备选的项目文档文件名、最大字节数，都是在它里面设的。

它就像 Codex 的「总控制台」。这一篇作为核心篇的收尾，我们把它彻底讲清楚。
## 一、先分清：config.toml 和 AGENTS.md 是两码事

新手最容易搞混的，就是 `config.toml` 和 `AGENTS.md`。它们都是"配置类"文件，但**性质完全不同**：

| | `AGENTS.md`（指令） | `config.toml`（配置） |
| :--- | :--- | :--- |
| 本质 | 给 AI 模型看的**自然语言指令** | 给 Codex 程序执行的**结构化规则** |
| 作用 | 影响 Codex **想怎么做** | 决定 Codex **被允许怎么做** |
| 约束力 | **软约束**：模型会参考，但可能变通 | **硬约束**：违反的操作直接被拦 |
| 格式 | Markdown，自由书写 | TOML，严格的键值对 |
| 例子 | "代码风格用函数式写法" | `approval_policy = "on-request"` |

一句话总结：**AGENTS.md 是"建议"，config.toml 是"法律"。**

你在 AGENTS.md 里写「不要删除文件」，Codex 大概率会照做，但它理论上仍有能力去删；而你在 config.toml 里把沙箱设成 `read-only`，那是从程序层面**真的拦住**，它想删都删不了。

所以：**风格、习惯、规范，写进 AGENTS.md；安全红线、硬性边界，配进 config.toml。**

> 对比 Claude Code：Claude Code 的配置文件是 `settings.json`（JSON 格式），Codex 用的是 `config.toml`（TOML 格式）。TOML 比 JSON 可读性好很多——支持注释、不需要到处加引号和逗号，配置项多了以后优势明显。

## 二、配置的层级与优先级

跟 AGENTS.md 一样，config.toml 也是**分层**的。同一个配置项可以在不同层级出现，**层级越"具体"，优先级越高**。

从高到低，你日常会碰到的有这几层：

| 优先级 | 层级 | 文件位置 | 用途 |
| :--- | :--- | :--- | :--- |
| 最高 | **命令行参数** | 启动时传入 | 临时覆盖，本次生效 |
| 高 | **项目级** | `<项目>/.codex/config.toml` | 团队共享的项目配置，提交到 Git |
| 中 | **用户级** | `~/.codex/config.toml` | 你所有项目的个人默认配置 |
| 低 | **企业级** | 系统级 `requirements.toml` | 公司 IT 强制下发的策略 |

日常真正会碰的就三层（企业级一般碰不到）：

- **用户级（`~/.codex/config.toml`）**：你个人的全局默认。比如"我习惯用 o3 模型""记忆系统默认开启"。
- **项目级（`<项目>/.codex/config.toml`）**：跟这个项目绑定的配置，提交到 Git，团队每个人拉下来都一样。
- **命令行参数**：启动时用 `--config key=value` 或 `-c key=value` 临时覆盖某个配置，只对本次会话生效。

```bash
# 临时覆盖模型和审批策略
codex -c model=o3 -c approval_policy=untrusted
```

优先级规则很简单：**命令行参数 > 项目级 > 用户级 > 企业级**。如果同一个配置项在多个层级都出现了，取优先级最高的那个值。

### 跟 Claude Code 的对比

| 对比维度 | Codex | Claude Code |
| :--- | :--- | :--- |
| 配置格式 | TOML（支持注释，可读性好） | JSON（不支持注释，严格格式） |
| 配置文件名 | `config.toml` | `settings.json` |
| 层级数量 | 4 层（命令行 > 项目 > 用户 > 企业） | 4 层（企业 > 项目本地 > 项目共享 > 用户） |
| 项目级位置 | `.codex/config.toml` | `.claude/settings.json` |
| 用户级位置 | `~/.codex/config.toml` | `~/.claude/settings.json` |
| 项目本地配置 | 无独立文件（用命令行覆盖） | `.claude/settings.local.json`（不提交 Git） |

一个值得注意的差异：Claude Code 有一个**项目本地配置**（`settings.local.json`），用来存你个人在某个项目里的配置且不提交 Git。Codex 目前没有这个概念——如果你想覆盖项目配置但不影响团队，要么用命令行参数，要么在用户级 config.toml 中设置。

## 三、常用配置项速查

config.toml 能配的东西很多，但日常高频用到的就下面这些。先上速查表，后面挑重点展开：

| 配置项 | 作用 | 示例值 |
| :--- | :--- | :--- |
| `model` | 默认使用的模型 | `"o3"` |
| `approval_policy` | 审批策略 | `"on-request"` |
| `sandbox_mode` | 沙箱模式 | `"workspace-write"` |
| `project_doc_fallback_filenames` | AGENTS.md 的备选文件名 | `["TEAM_GUIDE.md"]` |
| `project_doc_max_bytes` | AGENTS.md 最大字节数 | `32768` |
| `[features]` | 功能开关 | `memories = true` |
| `[tui]` | TUI 界面设置 | `vim_mode_default = true` |
| `[hooks.*]` | 钩子配置 | 见[Hooks 钩子](./10-Codex%20Hooks%20钩子.md) |
| `[memories]` | 记忆系统详细配置 | 见[记忆与 AGENTS.md](./07-Codex%20记忆与%20AGENTS.md) |
| `[sandbox_workspace_write]` | 沙箱写入配置 | 见[权限模式与沙箱](./08-Codex%20权限模式与沙箱.md) |

把常用的拼在一起，一份典型的用户级 config.toml 长这样：

```toml
# ~/.codex/config.toml —— 个人全局配置

# 默认模型
model = "o3"

# 审批策略：工作区内编辑自动放行，越界操作才问
approval_policy = "on-request"

# 开启记忆系统
[features]
memories = true

# TUI 界面设置
[tui]
vim_mode_default = false
```

再看一份项目级的：

```toml
# .codex/config.toml —— 团队项目配置

# 审批策略
approval_policy = "on-request"

# 沙箱：允许网络访问（项目需要安装依赖）
[sandbox_workspace_write]
network_access = true

# AGENTS.md 备选文件名
project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]

# 拦截危险命令的钩子
[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = ".codex/hooks/block-dangerous.sh"
timeout = 10
statusMessage = "安全检查中"
```

## 四、Profile 配置叠加

当你在不同场景下需要不同的配置组合时，Profile 就派上用场了。

### 什么是 Profile

Profile 是一组**命名的配置片段**，可以在启动时叠加到基础配置之上。比如你可能有这几个场景：

- **日常开发**：用默认配置就好
- **安全审计**：需要 `untrusted` 审批 + `read-only` 沙箱
- **自动化脚本**：需要 `never` 审批 + 网络访问

与其每次启动都手动传一堆命令行参数，不如把这些组合保存成 Profile。

### 怎么定义 Profile

每个 Profile 是一个**独立的 TOML 文件**，放在 `~/.codex/` 目录下，命名规则是 `<profile-name>.config.toml`：

```toml
# ~/.codex/audit.config.toml —— 安全审计 Profile
model = "o3"
approval_policy = "untrusted"
sandbox_mode = "read-only"
```

```toml
# ~/.codex/auto.config.toml —— 自动化 Profile
approval_policy = "never"

[sandbox_workspace_write]
network_access = true
```

```toml
# ~/.codex/fast.config.toml —— 轻量快速 Profile
model = "o4-mini"
```

注意：Profile 文件直接使用顶层键，**不需要**嵌套在 `[profile.xxx]` 下。每个文件就是一份独立的配置片段。

### 怎么使用 Profile

启动时用 `--profile`（简写 `-p`）指定：

```bash
# 以安全审计模式启动
codex -p audit

# 以自动化模式启动
codex -p auto

# 用轻量模型快速处理
codex -p fast "这个函数是干什么的？"
```

Profile 的配置会**叠加（merge）**到基础配置之上——Profile 中有的字段覆盖基础配置，Profile 中没有的字段保持基础配置的值。

**我的建议：** 至少定义一个 `audit` Profile，拿到不熟悉的项目时用它启动，心里踏实。其他 Profile 按你的实际需求来，不用贪多。

## 五、Feature Flags 功能开关

Codex 有一些实验性功能或新功能，不是默认开启的，需要通过 Feature Flags 来控制。

### 配置文件方式

在 config.toml 的 `[features]` 节下设置：

```toml
[features]
memories = true           # 记忆系统
goals = true              # 持久化目标与自动续接
hooks = true              # 生命周期钩子
multi_agent = true        # 多代理协作
plugins = true            # 插件系统
image_generation = true   # 图片生成
```

Codex 的 Feature Flags 分为**稳定功能**和**实验性功能**两类。稳定功能（如 `hooks`、`plugins`）通常默认开启；实验性功能（如 `memories`、`network_proxy`）需要手动开启。用 `codex features list` 可以看到完整的列表和每个功能的当前状态。

### 命令行方式

用 `codex features` 子命令管理：

```bash
# 列出所有可用的 Feature Flags 及其状态
codex features list

# 启用某个功能
codex features enable memories

# 禁用某个功能
codex features disable memories
```

### 会话内方式

在对话框里输入 `/experimental`，可以交互式地开启或关闭实验性功能。

**实用建议：** 稳定功能该开就开（比如 `memories`），实验性功能看更新日志再决定——Codex 迭代很快，今天的实验性功能可能下个版本就成标准功能了。

## 六、环境变量

Codex 支持的环境变量不多，但在 CI/CD 和脚本场景下很关键。

### 核心环境变量

| 环境变量 | 说明 |
| :--- | :--- |
| `CODEX_API_KEY` | API 密钥，仅用于 `codex exec` 非交互模式 |
| `CODEX_HOME` | Codex 配置目录的路径（默认 `~/.codex`） |
| `CODEX_NON_INTERACTIVE` | 设为 `true` 跳过安装器交互提示 |
| `CODEX_CA_CERTIFICATE` | PEM CA 证书包路径，企业 TLS 拦截场景使用 |
| `RUST_LOG` | 日志详细程度（`error` / `warn` / `info` / `debug` / `trace`） |
| `EDITOR` / `VISUAL` | `Ctrl + G` 打开外部编辑器时使用哪个编辑器 |

注意：沙箱模式和审批策略**没有对应的环境变量**，只能通过命令行参数 `--sandbox` 和 `-a` 来覆盖。

在 CI/CD 流水线中的标准做法：

```bash
export CODEX_API_KEY="sk-xxx"
codex exec -a never -s workspace-write "检查项目依赖的安全漏洞"
```

## 七、调试配置：确认你的配置生效了

配置文件一多、层级一叠加，有时候你不确定最终生效的到底是哪个值。Codex 提供了两种方式来查看：

### 方式一：/debug-config 命令

在 Codex 对话框里输入：

```
/debug-config
```

它会把当前生效的所有配置项列出来，包括每个值来自哪一层（用户级、项目级还是命令行参数），一目了然。

### 方式二：codex doctor

在终端里运行：

```bash
codex doctor
```

除了诊断环境问题，`doctor` 命令也会列出配置加载情况——它从哪里找到了配置文件、加载了哪些内容。如果某个配置没生效，看 `doctor` 的输出通常能找到原因。

## 八、config.toml 完整结构速览

最后给一个完整的配置文件骨架，方便你随时查阅。不需要每个字段都用上，按需配置就好：

```toml
# ============================================================
# Codex CLI 配置文件
# 用户级：~/.codex/config.toml
# 项目级：<项目>/.codex/config.toml
# ============================================================

# ---------- 基础设置 ----------
model = "o3"                              # 默认模型
approval_policy = "on-request"            # 审批策略：untrusted / on-request / never
sandbox = "workspace-write"               # 沙箱模式

# ---------- 项目文档设置 ----------
project_doc_fallback_filenames = []       # AGENTS.md 的备选文件名
project_doc_max_bytes = 32768             # AGENTS.md 最大字节数（默认 32 KiB）

# ---------- 功能开关 ----------
[features]
memories = false                          # 记忆系统（默认关闭）
# network_proxy.enabled = false           # 域名级网络代理

# ---------- TUI 界面 ----------
[tui]
vim_mode_default = false                  # 默认 Vim 模式

# ---------- 记忆系统详细配置 ----------
[memories]
generate_memories = true                  # 自动生成记忆
use_memories = true                       # 使用已有记忆
disable_on_external_context = true        # 使用外部工具时暂停记忆生成
min_rate_limit_remaining_percent = 20     # API 余量低于此比例时暂停

# ---------- 沙箱写入配置 ----------
[sandbox_workspace_write]
network_access = false                    # 网络访问（默认关闭）
writable_roots = []                       # 额外可写路径
exclude_tmpdir_env_var = false            # 是否排除 $TMPDIR
exclude_slash_tmp = false                 # 是否排除 /tmp

# ---------- 审批策略细粒度配置 ----------
[approval_policy.granular]
sandbox_approval = true                   # 沙箱提权需要审批
rules = true                             # 规则变更需要审批
mcp_elicitations = true                   # MCP 交互需要审批

# ---------- 自动审查 ----------
# approvals_reviewer = "auto_review"
# [auto_review]
# policy = "拒绝删除生产数据库的操作"

# ---------- Hooks 钩子 ----------
# 详见 Hooks 钩子 一文
# [[hooks.PreToolUse]]
# matcher = "^Bash$"
# [[hooks.PreToolUse.hooks]]
# type = "command"
# command = ".codex/hooks/check-safety.sh"

# ---------- Profile ----------
# [profile.audit]
# approval_policy = "untrusted"
# sandbox = "read-only"

# [profile.auto]
# approval_policy = "never"
```

## 结语

config.toml 的内容不少，但核心就三件事：配置要**分层管理**，用户级定个人默认、项目级定团队规矩、命令行参数做临时覆盖；常用的配置组合存成 **Profile**，启动时一个 `-p` 就能叠加生效；万一不确定哪条配置在生效，`/debug-config` 看当前生效值、`codex doctor` 看加载情况，查一下就清楚了。

如果你只记一条建议：**先把用户级 config.toml 配好（模型、记忆系统），然后每个项目按需加一份项目级配置**。大多数情况下，这就够了。

到这里，核心篇就全部讲完了。从下一篇开始进入实战篇，我们聊聊怎么用 [Plan 模式和 Goal 目标](./15-Codex%20Plan%20模式与%20Goal%20目标.md)来管理复杂任务。

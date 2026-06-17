## 能力越大，风险越大
Codex 能帮你写代码、改文件、跑命令——但反过来想，如果它不受约束地自作主张，一句 `rm -rf` 就可能让你的项目灰飞烟灭。

所以，Codex 从设计上就内置了两道防线：

- **审批策略（Approval Policy）**：决定哪些操作需要你点头才能执行。
- **沙箱（Sandbox）**：从操作系统层面限制 Codex 能碰什么文件、能不能访问网络。

两道防线是独立工作的。审批策略管的是"要不要问你"，沙箱管的是"就算你同意了，它能做到什么程度"。**即使你把审批策略设成"永不询问"，沙箱依然会在底层拦住越权操作。** 这跟 Claude Code 的权限机制有本质区别——Claude Code 的权限模式更像一个开关，控制"问不问你"；而 Codex 把"问不问你"和"能不能做"拆成了两个独立的层。

下面分开讲。

## 一、审批策略：它什么时候问你

Codex 提供三种审批策略，从严到松排列：

| 策略 | 自动放行的操作 | 需要你审批的操作 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **untrusted** | 已知安全的只读操作（如读取文件内容） | 状态变更命令、破坏性 Git 操作、沙箱提权、写入操作 | 接手陌生项目、安全审计 |
| **on-request**（默认） | 工作区内的文件编辑 | 沙箱提权、网络访问、工作区外的修改 | 日常开发（推荐） |
| **never** | 一切操作都不弹审批 | 无（但仍受沙箱约束） | 全自动流水线、CI/CD |

### 怎么理解默认的 on-request

**on-request** 是版本控制目录（即有 `.git` 的目录）的默认策略，也是绝大多数场景下的最佳选择。它的逻辑是：你在项目里改改代码、跑跑测试，这些属于"正常工作"，不需要每次都弹窗打断你；但如果 Codex 想做超出工作区范围的事——比如访问网络、修改系统文件、提升沙箱权限——它会停下来问你。

用过 Claude Code 的同学可以类比一下：Claude Code 的默认"普通模式"是每个风险操作都问；Codex 的 on-request 比这更宽松一些，**工作区内的编辑默认就放行了**。这意味着 Codex 在工作区内干活的流畅度更高，但你也需要更依赖沙箱来兜底（后面会讲）。

### untrusted：最严格的看门人

当你拿到一个不熟悉的代码仓库、或者需要让 Codex 在敏感环境里工作时，用 `untrusted` 策略。它只允许已知安全的只读操作自动通过，其余一律要你点头。虽然效率低一些，但胜在安心。

### never：完全不问

`never` 策略适合 CI/CD 流水线、自动化脚本这类无人值守的场景。Codex 不会弹任何审批提示，但沙箱的限制依然在。所以它不是"无法无天"，而是"不问你，但规矩还在"。

### 三种设置方式

**方式一：配置文件（推荐，一次配好长期生效）**

在项目的 `.codex/config.toml` 或全局配置 `~/.codex/config.toml` 中写入：

```toml
# .codex/config.toml
approval_policy = "on-request"  # 可选值：untrusted / on-request / never
```

**方式二：命令行参数（临时覆盖）**

```bash
# 以 untrusted 模式启动，适合临时提高警戒
codex -a untrusted
```

**方式三：会话内切换**

在 Codex 对话中输入斜杠命令：

```
/permissions
```

会打开权限管理界面，让你在当前会话内调整策略。这跟 Claude Code 的 `/permissions` 命令类似，都是用来做会话级别的权限微调。

**我的建议：** 配置文件里写 `on-request`，遇到敏感项目时用 `codex -a untrusted` 临时加严。`never` 留给自动化场景，日常开发别碰。

### 进阶：细粒度审批配置

如果你觉得三种策略的颗粒度太粗，Codex 还支持**细粒度配置**，让你精确控制每一类操作是否需要审批：

```toml
# codex.toml —— 细粒度审批策略
[approval_policy.granular]
sandbox_approval = true       # 沙箱提权需要审批
rules = true                  # 规则变更需要审批
mcp_elicitations = true       # MCP 交互需要审批
request_permissions = false   # 权限请求不需要审批（自动放行）
```

这个配置适合对安全有精细要求的团队。大多数个人开发者用三种策略中的一种就够了，不用在这里花太多时间。

### 进阶：自动审查（Auto-Review）

Codex 还有一个更高级的功能：**自动审查**。它会把符合条件的审批请求路由给一个"审查代理"，由审查代理来评估风险等级。

```toml
# codex.toml —— 开启自动审查
approvals_reviewer = "auto_review"

[auto_review]
policy = "拒绝任何涉及删除生产数据库的操作，允许常规的代码修改和测试命令。"
```

审查代理会把每个请求分为四个风险等级：**low**（低风险）、**medium**（中风险）、**high**（高风险）、**critical**（严重风险）。其中 **critical 级别的操作会被自动拒绝**，不需要你手动干预。

这个功能在团队协作中很有价值——你可以用自然语言定义一套审查策略，Codex 会据此自动过滤高风险操作。个人开发者如果项目简单，暂时用不上。

## 二、沙箱：操作系统层面的硬约束

审批策略是"软"防线——你可以选择不问。但**沙箱是"硬"防线**，它在操作系统层面限制 Codex 的能力，不管审批策略怎么设，沙箱该拦的照拦。

### 三种沙箱模式

| 沙箱模式 | 能读文件 | 能编辑文件 | 能执行命令 | 能访问网络 | 启动方式 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **read-only** | 能 | 不能 | 不能 | 不能 | 配置文件设置 |
| **workspace-write**（默认） | 能 | 工作区内可以 | 本地命令可以 | 默认关闭 | 默认就是这个 |
| **danger-full-access** | 能 | 任意位置 | 任意命令 | 能 | `--yolo` 参数 |

<!-- 此处配图 -->

### workspace-write：默认模式，重点掌握

**workspace-write** 是 Codex 的默认沙箱模式，也是你日常开发时 99% 的时间都在用的模式。它的核心逻辑是：**Codex 只能在你的项目目录内"搞事情"，出了这个范围就被锁死。**

具体来说：

- **可以**：读取文件、在工作区内编辑文件、运行本地命令
- **不可以**：访问网络（默认关闭）、修改工作区之外的文件
- **受保护路径**：`.git`、`.agents`、`.codex` 这三个目录在工作区内也是**只读**的，Codex 改不了。这能防止它篡改版本控制历史或修改自己的配置。

对比 Claude Code 的权限模式：Claude Code 默认每个文件修改都会问你一次，你手动确认后才写入；Codex 的 workspace-write 模式默认就允许工作区内的写入，不需要你逐个确认。**Codex 把安全责任更多交给了沙箱，而不是交给用户的手动审批。** 这是两者设计哲学的一个关键差异。

### read-only：纯观察模式

read-only 模式下 Codex 只能看、不能动。适合让 Codex 帮你分析代码、解释逻辑，但不允许它做任何修改。这跟 Claude Code 的"计划模式（Plan Mode）"有点像，但更彻底——Claude Code 的计划模式下还能读写，只是不执行；Codex 的 read-only 是连写都不行。

### danger-full-access：解除一切限制

用 `--yolo` 参数启动 Codex 就进入这个模式：

```bash
codex --yolo
```

参数名已经说明一切了。在这个模式下，沙箱形同虚设，Codex 可以做任何事。**除非你是在一个可以随时丢掉的临时环境里（比如 Docker 容器、CI runner），否则不要用。**

## 三、平台实现：沙箱在不同系统上怎么工作

沙箱不是 Codex 自己"凭空造"的，它依赖操作系统提供的安全机制。不同平台的实现方式不同，这会影响你的使用体验。

### macOS：Seatbelt 框架

macOS 上 Codex 使用 Apple 自家的 **Seatbelt 框架**（底层是 `sandbox-exec` 命令）。这是 macOS 原生的沙箱方案，**开箱即用**，不需要安装任何额外依赖。

如果你在 Mac 上用 Codex，沙箱默认就已经工作了，不需要做任何配置。这也是 macOS 用户的一个优势——不用折腾就能获得操作系统级别的安全隔离。

### Linux：bubblewrap + seccomp

Linux 上 Codex 依赖 **bubblewrap（bwrap）** 和 **seccomp** 来实现沙箱。bubblewrap 不是所有发行版都预装的，你可能需要手动安装：

```bash
# Ubuntu / Debian
sudo apt install bubblewrap

# Fedora
sudo dnf install bubblewrap

# Arch
sudo pacman -S bubblewrap
```

有两个特殊情况要注意：

- **Ubuntu 24.04 及以上版本**：需要额外加载 AppArmor 配置文件，否则 bubblewrap 可能无法正常工作。具体操作参考 Codex 官方文档的 Linux 安装指南。
- **Docker 容器内使用**：需要宿主机的 Linux 内核版本 >= 5.13。如果内核版本太低，沙箱功能会受限或无法启用。

### Windows：AppContainer

Windows 上 Codex 使用 **AppContainer** 机制，有两种运行模式：

| 模式 | 说明 | 推荐度 |
| :--- | :--- | :--- |
| **Elevated**（提升权限） | 创建独立的沙箱用户，隔离更彻底 | 推荐 |
| **Unelevated**（普通权限） | 使用受限 Token，隔离能力有限 | 不推荐 |

**如果你在 Windows 上用 Codex，优先用 Elevated 模式。** 它会创建一个专门的沙箱用户来运行 Codex 的操作，隔离效果更好。Unelevated 模式虽然不需要管理员权限，但安全性打了折扣。

## 四、网络控制：默认关闭是个好事

在 workspace-write 模式下，**网络访问默认是关闭的**。这意味着 Codex 执行的命令无法访问互联网——不能 `curl`、不能 `npm install`、不能 `git pull`。

为什么默认关闭？因为网络是最大的攻击面之一。如果 Codex 能随意访问网络，恶意 Prompt 注入就可能让它把你的代码上传到外部服务器。默认关闭网络，从根源上堵住了这条路。

### 需要联网时怎么办

有些场景确实需要网络（比如安装依赖、拉取远程仓库），可以在配置文件中手动开启：

```toml
# codex.toml —— 开启网络访问
[sandbox_workspace_write]
network_access = true
```

### 域名级精细控制

开启网络后，你可能不希望 Codex 能访问任意网站。Codex 支持**域级代理**，让你用白名单/黑名单控制可访问的域名：

```toml
# codex.toml —— 域名级网络控制
[features.network_proxy]
enabled = true

[features.network_proxy.domains]
"api.openai.com" = "allow"      # 允许访问 OpenAI API
"*.example.com" = "allow"       # 允许访问 example.com 及其子域名
"evil.com" = "deny"             # 明确禁止访问
```

这个功能在企业环境中特别有用——只放行公司内部的 API 和必要的包管理器域名，其他一律禁止。

## 五、工作区写入的高级配置

默认情况下，workspace-write 模式只允许 Codex 在当前项目目录内写入。但有时你需要它写入项目之外的某些路径（比如 Python 的 shims 目录），可以通过 `writable_roots` 来扩展：

```toml
# codex.toml —— 额外可写路径
[sandbox_workspace_write]
writable_roots = ["/Users/YOU/.pyenv/shims"]  # 把这个路径也设为可写
exclude_tmpdir_env_var = false                 # 是否排除 $TMPDIR
exclude_slash_tmp = false                      # 是否排除 /tmp
```

注意：`writable_roots` 里的路径要尽量精确，不要图方便把整个 home 目录加进去，那样沙箱就失去意义了。

## 六、审批策略 + 沙箱：怎么搭配

理解了两道防线之后，关键问题是：怎么搭配？

下面是我针对不同场景的推荐组合：

| 场景 | 审批策略 | 沙箱模式 | 理由 |
| :--- | :--- | :--- | :--- |
| 日常开发（推荐） | on-request | workspace-write | 效率和安全的平衡点，大多数时候用这套 |
| 接手陌生代码 | untrusted | workspace-write | 不熟悉的代码要多一层人工把关 |
| 只做代码分析 | on-request | read-only | 只看不动，零风险 |
| CI/CD 自动化 | never | workspace-write | 无人值守但沙箱兜底 |
| 临时测试环境 | never | danger-full-access | 环境可丢弃，效率优先 |

**新手的黄金组合：on-request + workspace-write。** 这是 Codex 的默认配置，不用改任何设置，开箱即用。等你对 Codex 的行为模式越来越熟悉，再根据需要调整。

## 七、跟 Claude Code 的对比

如果你是从 [Claude Code 权限模式](../01-Claude%20Code%20使用指南/08-Claude%20Code%20权限模式.md) 那篇读过来的，这里做一个横向对比，帮你快速理解两者的设计差异：

| 对比维度 | Claude Code | Codex |
| :--- | :--- | :--- |
| **防线层数** | 单层（权限模式） | 双层（审批策略 + 沙箱） |
| **默认行为** | 每个风险操作都弹窗确认 | 工作区内编辑自动放行，越界操作才问 |
| **操作系统级隔离** | 无 | 有（macOS Seatbelt / Linux bubblewrap / Windows AppContainer） |
| **网络控制** | 无专门的网络隔离 | 默认关闭网络，支持域名白名单 |
| **受保护路径** | 无特别保护 | `.git`、`.agents`、`.codex` 强制只读 |
| **完全放开** | `--dangerously-skip-permissions` | `--yolo` |
| **配置方式** | `Shift+Tab` 切换 / `.claude/settings.json` | `codex.toml` / 命令行参数 / `/permissions` |

一句话总结：**Claude Code 更依赖"人工确认"来保证安全，Codex 更依赖"沙箱隔离"来保证安全。** Claude Code 的思路是"做之前问你"，Codex 的思路是"不管问不问你，超出范围的事我就是做不了"。两种思路各有优劣——Claude Code 对用户更透明，Codex 的底线更硬。

## 结语

权限和沙箱的内容不少，但核心就两句话：**审批策略管"问不问你"**，`untrusted` 最严、`on-request` 刚好、`never` 全自动；**沙箱管"能不能做"**，`read-only` 只看、`workspace-write` 项目内可写、`danger-full-access` 全放开。

日常开发用默认的 **on-request + workspace-write** 就够了。如果你只记一条安全建议：**保持 Git 管理你的代码**。不管权限怎么配、沙箱怎么设，Git 都是你最后的后悔药。关于审批策略的会话内切换和更多配置细节，可以参考 [Codex 常用命令](./05-Codex%20常用命令.md) 和 [Codex 记忆与 AGENTS.md](./07-Codex%20记忆与%20AGENTS.md) 中的相关章节。

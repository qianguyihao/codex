## Codex CLI 是什么
如果你已经读过本系列的 [Claude Code 与 Codex 对比](./00-Claude%20Code%20与%20Codex%20对比.md)，对 Codex 应该不陌生了。这里再快速回顾一下：**Codex CLI** 是 OpenAI 推出的开源终端 AI 编程助手，定位和 Anthropic 的 Claude Code 一样——在命令行里用自然语言驱动代码读写、文件操作、Git 管理等日常开发任务。

不过两者的"出身"不太一样。Claude Code 是闭源产品，用 TypeScript 写的；Codex CLI 则是 **Apache-2.0 开源协议**，用 **Rust** 编写（代码库 96.1% 是 Rust），GitHub 仓库 [github.com/openai/codex](https://github.com/openai/codex) 已经有近 9 万颗 Star。Rust 带来的好处很直接：启动速度快、内存占用低、二进制分发简单——不需要依赖 Node.js 运行时也能跑起来。

本文的目标很明确：帮你在 10 分钟内完成安装、登录和第一条指令，让 Codex 在你的终端跑起来。

## 前置准备

### 系统要求

先确认你的系统满足最低要求：

| 平台 | 最低版本 | 推荐 |
| :--- | :--- | :--- |
| macOS | 12 (Monterey) 或更新 | 最新版 macOS |
| Linux | Ubuntu 20.04+ / Debian 10+ | Ubuntu 22.04+ |
| Windows | Windows 10 1809+（尽力支持） | Windows 11 |
| 内存 | 最低 4GB | 8GB 或更多 |

### 可选但推荐的工具

- **Git 2.23+**：Codex 的很多功能（代码提交、分支管理、diff 查看）都依赖 Git，强烈建议先装好。
- **VS Code 或其他编辑器**：Codex 在终端里工作，但你总需要一个编辑器来查看和微调代码。

跟 Claude Code 不同，Codex CLI 是编译好的原生二进制，**不强制依赖 Node.js**（除非你选择 npm 方式安装）。这意味着如果你只是想快速体验，连 Node.js 都不用装。

## 安装方式

Codex 提供了五种安装方式。我先列一个总览表格，帮你快速判断选哪种，后面再逐一展开。

| 安装方式 | 适用平台 | 自动更新 | 依赖 | 推荐程度 |
| :--- | :--- | :--- | :--- | :--- |
| **Standalone 安装器** | macOS / Linux / Windows | 是 | 无 | **首选推荐** |
| npm | 全平台 | 否 | Node.js 22+ | 适合 Node.js 用户 |
| Homebrew | 仅 macOS | 否 | Homebrew | macOS 备选 |
| 预编译二进制 | 全平台 | 否 | 无 | 离线环境 |
| 源码编译 | 全平台 | 否 | Rust 工具链 | 开发者/贡献者 |

**如果你不确定选哪个，直接用方式一（Standalone 安装器），不会错。** 零依赖、自动更新、官方推荐，是最省心的选择。

### 方式一：Standalone 安装器（官方推荐）

这是 OpenAI 官方推荐的方式，也是我最推荐的。一行命令搞定，不需要提前安装 Node.js 或任何包管理器。

**macOS / Linux** —— 打开终端，执行：

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

**Windows** —— 打开 PowerShell，执行：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

安装脚本会自动把 `codex` 放到 `~/.local/bin/` 目录下。如果你的 `PATH` 里没有这个路径，安装完可能会提示你手动添加。macOS / Linux 用户执行：

```bash
# 如果你用的是 zsh（macOS 默认）
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

# 如果你用的是 bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

Standalone 安装的最大优势是**自动更新**——后台会静默检查新版本并升级，你完全不用操心。Claude Code 的原生安装也有同样的机制，这一点两者体验一致。

**CI/CD 环境提示**：如果你需要在持续集成流水线里安装 Codex（无人值守、无交互式终端），设置环境变量即可跳过交互提示：

```bash
CODEX_NON_INTERACTIVE=1 curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

### 方式二：npm 安装

如果你本身就在用 Node.js 生态，npm 安装也可以：

```bash
npm install -g @openai/codex
```

这里有一个**特别容易踩的坑**：npm 上的包名是 `@openai/codex`，而不是 `codex`。如果你直接 `npm install -g codex`，装到的是一个 2012 年发布的无关包，跟 OpenAI 没有任何关系。我见过不少人在这里踩坑，装完之后一脸懵——"怎么跟教程说的完全不一样？"就是因为装错了包。

npm 安装的要求和注意事项：

- **需要 Node.js 22 或更高版本**。版本不够会安装失败。检查你的 Node 版本：`node -v`
- **不会自动更新**。需要手动升级：`npm update -g @openai/codex`
- 卸载命令：`npm uninstall -g @openai/codex && rm -rf ~/.codex`

相比 Standalone 方式，npm 安装多了一个 Node.js 22+ 的硬性依赖，又没有自动更新，所以除非你有特殊理由（比如公司统一用 npm 管理全局工具），否则不建议用这种方式。

### 方式三：Homebrew 安装（仅 macOS）

macOS 用户如果习惯用 Homebrew 管理软件：

```bash
brew install --cask codex
```

注意是 `--cask`，不是普通的 `brew install`。

同样**不会自动更新**，需要手动：

```bash
brew upgrade codex
```

跟 Claude Code 的 Homebrew 安装体验类似，如果你本来就用 Homebrew 管理其他开发工具，那用它来装 Codex 也挺顺手。但如果你不是 Homebrew 用户，没必要为了装 Codex 去专门装一个 Homebrew。

### 方式四：直接下载预编译二进制

如果你在离线环境或者不想通过包管理器，可以直接从 GitHub Releases 页面下载对应平台的二进制文件：

下载地址：[github.com/openai/codex/releases](https://github.com/openai/codex/releases)

可用平台：

- macOS ARM64（Apple Silicon，M 系列芯片）
- macOS x86_64（Intel 芯片）
- Linux x86_64
- Linux ARM64

下载后放到 `PATH` 中的任意目录（比如 `/usr/local/bin/`）即可。macOS 用户下载后可能会遇到系统的"未验证开发者"拦截，执行以下命令解除：

```bash
xattr -d com.apple.quarantine /usr/local/bin/codex
```

### 方式五：从源码编译

这种方式适合想参与 Codex 开源贡献、或者需要修改源码的开发者：

```bash
git clone https://github.com/openai/codex.git
cd codex/codex-rs
cargo build --release  # 编译后的二进制在 target/release/codex
```

需要先安装 [Rust 工具链](https://rustup.rs/)。普通用户没必要走这条路。

## 登录认证

安装完成后，下一步是登录。Codex 提供了多种认证方式，适用于不同场景。

### 方式一：ChatGPT 登录（推荐）

最简单的方式。直接运行 `codex`，首次启动时它会提示你登录，选择 **Sign in with ChatGPT**：

```bash
codex
# 首次运行会提示登录，选择 Sign in with ChatGPT
# 自动打开浏览器进行 OAuth 授权
```

<!-- 此处配图：首次运行 codex 的登录选择界面 -->

浏览器会弹出 ChatGPT 的授权页面，确认后自动完成登录。整个过程跟 Claude Code 登录 Anthropic 账号的体验几乎一样——选择账号、点击授权、回到终端。

**这种方式适合绝大多数用户**，前提是你有一个 ChatGPT 账号（Free、Plus、Pro、Business、Enterprise 都行，不同套餐的可用模型和用量不同，详见 [Codex 套餐与定价](./02-Codex%20套餐与定价.md)）。

### 方式二：设备码登录

如果你在没有浏览器的环境（比如远程服务器、SSH 会话），可以用设备码方式：

```bash
codex login --device-auth
```

终端会显示一个设备码和一个 URL，你在任意有浏览器的设备上访问这个 URL、输入设备码即可完成认证。跟很多流媒体 App 在电视上登录的体验类似。

### 方式三：API Key

如果你有 OpenAI 的 API Key，可以通过环境变量直接使用：

```bash
export OPENAI_API_KEY="sk-..."  # 替换成你的真实 Key
codex
```

也可以通过 stdin 传入：

```bash
echo "sk-..." | codex login --with-api-key
```

API Key 方式的好处是灵活，特别适合 CI/CD 场景或者需要精确控制计费的开发者。但对普通用户来说，ChatGPT 登录更省心——你不需要去后台生成和管理 Key。

### 凭证存储

登录后的凭证会存储在操作系统的**密钥环**（macOS Keychain / Linux Secret Service / Windows Credential Manager）中。如果你的系统不支持密钥环，凭证会回退存储到 `~/.codex/auth.json`。

几个常用的认证管理命令：

```bash
codex login status   # 查看当前登录状态
codex logout         # 登出当前账号
```

## 验证安装

一切就绪后，运行 Codex 自带的诊断命令做一次全面检查：

```bash
codex doctor
```

<!-- 此处配图：codex doctor 的输出截图 -->

`codex doctor` 会检查以下内容：

- Codex 版本号和安装方式
- 登录状态是否正常
- 系统环境是否满足要求
- 沙箱功能是否可用（Linux 需要 `bwrap`，macOS 使用自带的 Seatbelt）
- 配置文件是否有问题

如果所有检查项都是绿色通过，说明安装没有问题。如果有红色或黄色警告，按照提示修复即可。

关于沙箱的补充说明：**Codex 在 Linux 上的沙箱依赖 `bubblewrap`（bwrap）**，如果你的 Linux 系统没有预装，需要手动安装：

```bash
# Ubuntu / Debian
sudo apt install bubblewrap

# Fedora
sudo dnf install bubblewrap
```

macOS 使用系统自带的 **Seatbelt** 沙箱机制，不需要额外安装任何东西。关于沙箱的更多细节，我们会在 [Codex 权限模式与沙箱](./08-Codex%20权限模式与沙箱.md) 中详细展开。

## 更新与卸载

### 更新

不同安装方式对应不同的更新方式：

```bash
# Standalone 安装（通常自动更新，也可以手动触发）
codex update

# npm 安装
npm update -g @openai/codex

# Homebrew 安装
brew upgrade codex

# 预编译二进制 / 源码编译：重新下载或重新编译
```

你也可以重新运行 Standalone 安装脚本来强制更新到最新版，它会覆盖旧版本。

### 卸载

```bash
# Standalone 安装
rm -f ~/.local/bin/codex && rm -rf ~/.codex

# npm 安装
npm uninstall -g @openai/codex && rm -rf ~/.codex

# Homebrew 安装
brew uninstall --cask codex && rm -rf ~/.codex
```

`~/.codex` 目录存放了配置和认证信息，卸载时记得一起清理。

## 企业网络代理

如果你在公司内网环境，需要通过代理才能访问外网，Codex 支持通过环境变量配置代理：

```bash
# HTTP/HTTPS 代理
export HTTPS_PROXY=http://your-proxy:8080
export https_proxy=http://your-proxy:8080

# 如果公司使用自签名 CA 证书
export CODEX_CA_CERTIFICATE=/path/to/ca.pem
```

把这些配置加到你的 shell 配置文件（`~/.zshrc` 或 `~/.bashrc`）里，就不用每次手动设置了。

## 试试你的第一条指令

安装、登录、验证都搞定了，现在来体验一下。进入你的项目目录，启动 Codex：

```bash
cd your-project
codex
```

Codex 启动后会进入一个**全屏 TUI（Terminal User Interface）界面**——这跟 Claude Code 有点不一样。Claude Code 启动后是一个简洁的输入框，而 Codex 的 TUI 更像一个完整的终端应用，有状态栏、输出面板等区域。

<!-- 此处配图：codex 启动后的 TUI 界面 -->

在提示框中输入自然语言就能开始工作。试试这些指令感受一下：

```
帮我介绍一下这个项目的整体结构
找出所有 TODO 注释并列一个清单
最近一次 commit 改了什么？帮我 review 一下
```

Codex 会阅读你的代码库、理解项目结构，然后执行任务。过程中如果需要执行命令或修改文件，它会先告诉你它打算做什么，等你确认后再执行。这种**人在回路（human-in-the-loop）**的工作模式和 Claude Code 是一样的——AI 提出方案，你来决定是否放行。

## 结语

到这里，Codex 已经在你的终端准备就绪了。回顾一下关键步骤：安装推荐 Standalone 方式（一行命令、零依赖、自动更新），登录推荐 ChatGPT OAuth 方式，安装完跑一下 `codex doctor` 确认状态。

不过装好只是起点。你可能注意到了，登录时不同的 ChatGPT 套餐能使用的模型和用量差别很大——该买哪个套餐、怎么选最划算？这正是下一篇要解决的问题：[Codex 套餐与定价](./02-Codex%20套餐与定价.md)。

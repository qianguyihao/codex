## 给 Codex 装上外挂
Codex 自带的能力已经不弱：读写文件、跑命令、搜网页、生成图片。但你总会遇到它力所不及的时刻——帮你读 Figma 设计稿、查 Sentry 线上报错、获取某个库的最新文档。这些事，光靠终端里的命令行是搞不定的。

**MCP（Model Context Protocol，模型上下文协议）** 就是为此而生的。它是一套开放标准协议，让 AI 工具能够连接外部服务和数据源。你可以把它理解为一个"插座规范"：只要外部服务按照 MCP 的规范做一个"插头"（即 **MCP Server**），Codex 就能直接把它插上用。

如果你学过 Claude Code 系列，会发现这个概念完全一样——MCP 本身是 Anthropic 提出的开放协议，Claude Code 和 Codex 都支持它。**协议是同一套，但两边的命令和配置格式不同。** 下面我们从零开始，讲清楚 Codex 这边怎么玩。

## 一、两种连接方式

MCP Server 跟 Codex 之间的"连法"，Codex 支持两种：

| 连接方式 | 运行位置 | 适用场景 | 举例 |
| :--- | :--- | :--- | :--- |
| **STDIO** | 你本地电脑（作为子进程启动） | 本地工具、CLI 类服务 | Context7、Playwright |
| **Streamable HTTP** | 远程服务器（通过 URL 访问） | 云端 SaaS 服务 | Figma、Sentry |

选择很简单：

- 工具跑在你本地 → **STDIO**。Codex 会帮你把它当子进程启动，通信走标准输入输出，没有网络开销。
- 工具部署在远端 → **Streamable HTTP**。通过 URL 访问，通常还需要带上认证信息。

跟 Claude Code 对比一下：Claude Code 支持 stdio、HTTP 和已废弃的 SSE 三种；Codex 直接砍掉了 SSE，只保留 STDIO 和 Streamable HTTP。更干净，不用纠结选哪个。

## 二、添加 MCP Server

核心命令是 `codex mcp add`，两种连接方式各有不同的用法。

### 2.1 添加 STDIO 类型的 Server

基本语法：

```bash
codex mcp add <名字> -- <启动命令>
```

`--`（两个减号）是分隔符，告诉 Codex"后面这串是用来启动 Server 的命令"。这个分隔符不能省。

来看一个实际例子——添加 Context7，一个能拉取任意库最新文档的 MCP Server：

```bash
# 添加 Context7 MCP Server
codex mcp add context7 -- npx -y @upstash/context7-mcp
```

装完后，你在对话里说"帮我查一下 React Router v7 的路由配置方式"，Codex 就能通过 Context7 去获取最新的官方文档，而不是靠它训练数据里可能过时的记忆。

如果 Server 需要环境变量，用 `--env` 传入：

```bash
# 带环境变量的写法
codex mcp add my-server --env API_KEY=sk-xxxx --env REGION=us-east-1 -- node server.js
```

### 2.2 添加 HTTP 类型的 Server

基本语法：

```bash
codex mcp add <名字> --url <服务地址>
```

比如添加 Figma 的 MCP Server：

```bash
# 添加 Figma MCP Server，使用 Bearer Token 认证
codex mcp add figma --url https://mcp.figma.com/mcp --bearer-token-env-var FIGMA_OAUTH_TOKEN
```

这里 `--bearer-token-env-var` 指定了一个**环境变量名**（注意，是变量名，不是变量值）。Codex 启动时会从你的环境变量里读取 `FIGMA_OAUTH_TOKEN` 的值，作为 Bearer Token 发给 Figma。这样你不用在命令里明文写密钥。

对于支持 OAuth 的服务，还可以用 OAuth 方式认证：

```bash
# 用 OAuth 方式添加
codex mcp add my-service --url https://api.example.com/mcp --oauth-client-id my-client-id
```

### 2.3 添加命令速查

| 你想做的事 | 命令 |
| :--- | :--- |
| 添加 STDIO Server | `codex mcp add <名字> -- <启动命令>` |
| 添加 HTTP Server | `codex mcp add <名字> --url <地址>` |
| 带环境变量 | 加 `--env KEY=VALUE`（可多次使用） |
| Bearer Token 认证 | 加 `--bearer-token-env-var <变量名>` |
| OAuth 认证 | 加 `--oauth-client-id <客户端ID>` |

## 三、管理已有的 MCP Server

装好 Server 之后，日常管理靠以下几条命令：

```bash
# 列出所有已配置的 Server
codex mcp list

# 以 JSON 格式输出（方便脚本处理）
codex mcp list --json

# 查看某个 Server 的详细配置
codex mcp get context7

# 同样支持 JSON 输出
codex mcp get context7 --json

# 删除一个 Server
codex mcp remove context7
```

`codex mcp list` 是你排查问题的第一站——它会显示每个 Server 当前的状态。如果某个 Server 没启动起来或者认证失败，这里一目了然。

### 会话内查看：/mcp 命令

在 Codex 对话中输入：

```text
/mcp
```

会显示所有 Server 的连接状态和它们提供的工具列表。如果你想看更详细的信息（比如每个工具的参数定义），用：

```text
/mcp verbose
```

这跟 Claude Code 里的 `/mcp` 命令体验类似，都是在会话里快速检查 MCP 状态的入口。

### OAuth 登录与登出

对于使用 OAuth 认证的 Server，Codex 提供了专门的登录和登出命令：

```bash
# OAuth 登录，浏览器会弹出授权页面
codex mcp login figma

# 指定 OAuth 授权范围
codex mcp login figma --scopes read,write

# 登出，移除本地保存的 OAuth 凭证
codex mcp logout figma
```

## 四、配置文件：config.toml

命令行添加 Server 适合快速试用，但如果你要长期维护多个 Server、精细控制参数，**写配置文件是更好的选择**。Codex 的 MCP 配置写在 `config.toml` 里，用 TOML 格式。

> 跟 Claude Code 对比：Claude Code 的 MCP 配置分散在 `.mcp.json`（项目级）和 `~/.claude.json`（用户级），用 JSON 格式；Codex 统一在 `config.toml` 里，用 TOML 格式。格式不同，但思路一样。

### 4.1 STDIO Server 的配置

```toml
# config.toml —— STDIO 类型的 MCP Server 配置

[mcp_servers.context7]
command = "npx"                          # 启动命令
args = ["-y", "@upstash/context7-mcp"]   # 命令参数
env_vars = ["LOCAL_TOKEN"]               # 从环境变量中透传的变量名列表
cwd = "/path/to/project"                 # Server 的工作目录（可选）

[mcp_servers.context7.env]               # 额外的环境变量
MY_ENV_VAR = "MY_ENV_VALUE"
```

几个要点：

- `command` + `args` 就是你在命令行里 `--` 后面写的那些东西，拆开了写。
- `env_vars` 是一个变量名列表，Codex 会自动把你系统环境中这些变量的值传给 Server。适合传 API Key 之类的敏感信息，不用在配置文件里明文写值。
- `[mcp_servers.context7.env]` 则是直接设置键值对，适合非敏感的配置项。

### 4.2 HTTP Server 的配置

```toml
# config.toml —— HTTP 类型的 MCP Server 配置

[mcp_servers.figma]
url = "https://mcp.figma.com/mcp"            # 服务地址
bearer_token_env_var = "FIGMA_OAUTH_TOKEN"   # Bearer Token 环境变量名
http_headers = { "X-Figma-Region" = "us-east-1" }  # 自定义 HTTP 头
```

`http_headers` 可以传自定义请求头，某些服务需要通过请求头指定区域、版本之类的参数。

### 4.3 工具级别的精细控制

这是 Codex MCP 配置中比较强大的部分——你可以控制到单个工具的粒度：

```toml
[mcp_servers.chrome_devtools]
enabled_tools = ["open", "screenshot"]   # 只启用这些工具
disabled_tools = ["execute_js"]          # 禁用这些工具
default_tools_approval_mode = "prompt"   # 默认审批模式：auto / prompt / approve
startup_timeout_sec = 20                 # Server 启动超时（秒）
tool_timeout_sec = 45                    # 单个工具调用超时（秒）
enabled = true                           # 是否启用这个 Server

# 针对单个工具设置审批模式
[mcp_servers.chrome_devtools.tools.open]
approval_mode = "approve"   # open 工具每次调用都需要手动批准
```

三种审批模式的含义：

| 模式 | 行为 | 适合场景 |
| :--- | :--- | :--- |
| **auto** | 自动执行，不问你 | 完全信任的只读工具 |
| **prompt** | 弹窗提示，你点确认才执行 | 大部分工具的默认选择 |
| **approve** | 每次都需要明确批准 | 有副作用的危险操作（如删除、写入） |

**我的建议是：** 大部分 Server 保持 `prompt` 默认即可。只有你特别信任、且是只读操作的工具（比如查文档），才设成 `auto`。涉及写入、删除等操作的工具，考虑用 `approve`。

### 4.4 OAuth 全局配置

如果你的开发环境比较特殊（比如在远程开发机上，浏览器回调地址不是 localhost），可以在 config.toml 里调整 OAuth 的回调配置：

```toml
# OAuth 回调端口（默认是随机端口）
mcp_oauth_callback_port = 5555

# 自定义回调 URL（远程开发机场景）
mcp_oauth_callback_url = "https://devbox.example.internal/callback"
```

普通本地开发不需要改这些，保持默认就行。

## 五、实战：用 Context7 获取最新库文档

光讲语法太枯燥，我们走一遍完整的流程。

场景：你在用 Next.js 15 开发项目，但 Codex 的训练数据里 Next.js 的内容可能不够新。你想让它能随时拉取最新的官方文档。

**第一步：安装 Context7**

```bash
codex mcp add context7 -- npx -y @upstash/context7-mcp
```

**第二步：确认安装成功**

```bash
codex mcp list
```

你应该能看到 `context7` 出现在列表里，状态为已连接。

**第三步：在对话中使用**

进入 Codex 会话，直接提需求：

```text
帮我用 Next.js 15 的 App Router 写一个带身份认证的中间件，
先查一下最新的官方文档确认 middleware 的写法有没有变化。
```

Codex 会自动调用 Context7 提供的工具去拉取 Next.js 最新文档，然后基于最新信息给你写代码。你不需要手动指定"用 Context7 去查"——Codex 自己会判断什么时候需要调外部工具。

**第四步（可选）：写入配置文件固化**

如果你确定这个 Server 长期都要用，可以把它写到 config.toml 里：

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
```

这样就不用每次重新 `codex mcp add` 了。

## 六、常用 MCP Server 推荐

MCP 生态里 Server 数量已经非常多，挑花眼很正常。以下是我筛选过的、**官方或大厂维护、实际用下来确实靠谱**的几个：

| MCP Server | 用途 | 连接方式 | 一句话点评 |
| :--- | :--- | :--- | :--- |
| **Context7** | 拉取任意库的最新文档 | STDIO | 解决"AI 知识过时"的第一利器，强烈推荐 |
| **OpenAI Docs MCP** | 查询 OpenAI 官方文档 | STDIO | 用 Codex 本身就在 OpenAI 生态，查自家文档很顺 |
| **Playwright** | 浏览器自动化 | STDIO | 让 Codex 打开网页、点按钮、做 E2E 测试 |
| **Chrome DevTools** | 浏览器调试 | STDIO | 比 Playwright 更轻量，适合快速调试页面 |
| **Figma** | 读取 Figma 设计稿 | HTTP | 设计稿转代码的关键桥梁 |
| **Sentry** | 查看线上错误追踪 | HTTP | 让 Codex 直接读 Sentry 报错，然后帮你修 bug |
| **GitHub** | GitHub API 操作 | HTTP | 管理 PR、Issue、Review，不用离开终端 |

**如果只装一个，我推荐 Context7。** 原因很简单：AI 编程最大的痛点就是知识过时，Context7 直接解决这个问题。你让 Codex 写代码时，它能实时查到最新的 API 和用法，代码质量会有质的提升。

> 跟装 App 一样，别贪多。每个 MCP Server 都会占用上下文窗口、增加启动时间。按你当下的需求装两三个就够了，用到新的再加。

## 七、Codex 自身作为 MCP Server

一个有意思的能力：Codex 不仅能连接别人的 MCP Server，**它自己也能变成一个 MCP Server**，供其他 AI 工具调用。

```bash
# 启动 Codex 的 MCP Server 模式
codex mcp-server
```

这在什么场景下有用？比如你在用另一个支持 MCP 的 AI 工具（可能是某个 IDE 插件或者自建的 Agent），想让它借用 Codex 的文件编辑和命令执行能力，就可以把 Codex 当作一个 MCP Server 接入。这属于进阶玩法，大部分日常开发用不到，但知道有这个能力就行。

## 八、跟 Claude Code 的 MCP 对比

如果你从 Claude Code 系列学过来，这张表帮你快速理清两边的差异：

| 对比项 | Claude Code | Codex |
| :--- | :--- | :--- |
| MCP 协议版本 | 相同（MCP 是开放标准） | 相同 |
| 添加命令 | `claude mcp add` | `codex mcp add` |
| 连接方式 | stdio / HTTP / SSE（已废弃） | STDIO / Streamable HTTP |
| 配置文件格式 | JSON（`.mcp.json`） | TOML（`config.toml`） |
| 配置作用范围 | local / project / user | 统一在 config.toml 中管理 |
| 团队共享 | `.mcp.json` 提交到 Git | config.toml 提交到 Git |
| 工具级审批控制 | 有（权限系统） | 有（approval_mode: auto/prompt/approve） |
| 会话内查看 | `/mcp` | `/mcp` 或 `/mcp verbose` |
| 自身作为 Server | `claude mcp serve` | `codex mcp-server` |

核心结论：**协议层面完全兼容**——同一个 MCP Server（比如 Context7、Playwright）两边都能用，不用找不同版本。差异只在命令和配置格式上。如果你在 Claude Code 里已经用顺了某些 MCP Server，迁移到 Codex 只需要重新 `codex mcp add` 一遍就行。

## 九、安全提醒

MCP Server 本质上是第三方代码。它在你的环境里运行，能借着 Codex 的权限访问你的文件和数据。几条原则要守住：

1. **只装可信来源的 Server**。OpenAI 官方推荐的、大厂维护的优先。社区里来路不明的，先看看 GitHub star 数和维护频率再决定。
2. **敏感信息走环境变量**。API Key、Token 这些永远不要明文写在 config.toml 里。用 `env_vars` 或 `bearer_token_env_var` 从环境变量读取。
3. **善用工具级审批**。对有副作用的工具（写入、删除、发请求）设置 `approval_mode = "approve"`，让它每次执行前都问你一声。
4. **不确定的先试用再固化**。新接触的 Server 先用命令行 `codex mcp add` 试一试，确认靠谱了再写入 config.toml。
5. **控制超时**。`startup_timeout_sec` 和 `tool_timeout_sec` 别设太大，避免某个异常的 Server 把你的会话卡住。

## 结语

MCP 是 Codex 最重要的扩展机制之一。它让 Codex 从一个"只能在终端里读写文件"的工具，变成了能对接整条开发工具链的中枢。

这篇文章覆盖了日常使用的核心场景。如果你想进一步了解 Codex 的插件机制（Plugins 是比 MCP 更高层的封装，可以把 MCP Server、Skills、Hooks 打包在一起分发），可以继续阅读下一篇 [Codex Plugins 插件](./13-Codex%20Plugins%20插件.md)。

关于 config.toml 的完整配置项——包括 MCP 之外的审批策略、Profile 叠加、Feature Flags 等——会在 [Codex 配置详解](./14-Codex%20配置详解.md) 中统一梳理。

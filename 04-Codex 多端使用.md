
## Codex 不只是一个终端工具
很多人第一次听到 Codex，脑子里的画面就是一个黑底白字的终端窗口。没错，终端 CLI 确实是 Codex 的核心形态，但如果你以为它只能在终端里用，那就低估它了。

Codex 目前有**四种使用形态**：终端 CLI、桌面应用、IDE 集成、云端异步任务。它们面向不同的场景，覆盖了从"一个人在终端里写代码"到"把耗时任务扔到云端跑"的完整工作链条。

先看一张总览表，建立全局认知：

| 形态 | 一句话定位 | 适用场景 | 订阅要求 |
| :--- | :--- | :--- | :--- |
| **终端 CLI** | 核心交互入口 | 日常开发、脚本自动化、CI/CD | 免费可用，Pro 及以上体验更好 |
| **Codex Desktop** | 独立桌面应用 | 不想开终端、想要图形界面的用户 | 免费可用 |
| **IDE 集成** | 编辑器内嵌助手 | VS Code / JetBrains 用户，边写代码边提问 | 免费可用 |
| **Codex Cloud** | 云端异步智能体 | 耗时任务、并行处理多个需求 | Plus 及以上 |

如果你学过本教程的 Claude Code 系列，会发现 Codex 的多端布局跟 Claude Code 有相似之处，但在细节上有不少差异——尤其是 Cloud 云端任务这一块，两者的设计思路截然不同。下面我们逐一展开。

## 终端 CLI：最灵活的核心形态

终端 CLI 是 Codex 的"本体"，其他所有形态都是在它的基础上做的封装。掌握 CLI，你就掌握了 Codex 的全部能力。

### 交互模式：全屏 TUI

最常用的方式，直接敲一个 `codex` 就行：

```bash
codex
```

这会启动一个**全屏 TUI（终端用户界面）**，你可以在里面输入提示语、查看 Codex 的思考过程和执行结果。跟 Claude Code 的交互模式类似，但 Codex 的 TUI 在视觉上更接近传统终端应用的风格。

你也可以在启动时直接附带一条提示语，跳过等待输入的步骤：

```bash
codex "explain this codebase"
```

这条命令会启动 TUI 并立即开始处理你的请求。

### 非交互模式：codex exec

当你需要在脚本里调用 Codex、或者在 CI/CD 流水线中使用它时，**非交互模式**才是正解：

```bash
codex exec "给这个函数写单元测试，输出到 stdout"
```

`codex exec` 会以**流式输出**的方式返回结果，不会启动全屏 TUI，执行完就退出。这让 Codex 可以像普通命令行工具一样被管道、重定向和脚本调用。

举个实际的例子——用 Codex 批量给 Python 文件生成 docstring：

```bash
# 找到所有缺少 docstring 的 Python 文件，逐个让 Codex 补上
for file in $(grep -rL '"""' src/*.py); do
    codex exec "给 $file 中的所有函数和类补上 docstring，保持原有代码不变"
done
```

**对比 Claude Code：** Claude Code 的非交互模式用的是 `claude -p "prompt"` 加 `--output-format` 参数，而 Codex 用的是独立的 `codex exec` 子命令。两者目标一致，但命令风格不同。如果你两个工具都用，注意别搞混了。

## Codex Desktop：图形界面入口

2026 年 2 月，OpenAI 发布了 **Codex Desktop** macOS 版（Windows 版预计 2026 年下半年推出）。它本质上是 Codex CLI 的图形化封装，底层跑的是 `codex app-server`（一个本地应用服务器）。

### 启动方式

```bash
# 直接启动，打开默认工作区
codex app

# 指定工作区路径
codex app /path/to/your/project
```

也可以像普通 macOS 应用一样从 Launchpad 或 Dock 启动。

### 桌面应用适合谁

坦白说，如果你是一个习惯了终端操作的开发者，桌面应用给你的体验提升有限——它能做的事，终端 CLI 都能做。但以下两类人可能会更喜欢桌面应用：

1. **不习惯终端操作的用户**：产品经理、设计师、技术写作者，想用 Codex 做一些轻量级的代码生成或技术调研，但不想碰命令行。
2. **想要独立窗口的开发者**：有些人喜欢把 AI 助手放在一个独立的窗口里，跟编辑器并排显示，而不是嵌在 IDE 内部。

**我的判断：** 桌面应用目前还处于比较早期的阶段，功能上跟 CLI 高度重合。如果你已经用惯了终端或 IDE 插件，暂时没必要特意切换到桌面应用。等 Windows 版发布、功能进一步完善之后，它可能会成为非开发者的首选入口。

## IDE 集成：写代码时最顺手的方式

对大多数开发者来说，IDE 集成可能是日常用得最多的形态。道理很简单——你本来就在编辑器里写代码，AI 助手就在旁边，改完代码直接看 diff，不用切窗口。

### 支持的 IDE

| IDE | 安装方式 | 备注 |
| :--- | :--- | :--- |
| **VS Code** | 扩展市场搜索 `openai.chatgpt`，安装即可 | 体验最完整 |
| **Cursor** | 同上，与 VS Code 共享扩展市场 | 兼容 |
| **Windsurf** | 同上 | 兼容 |
| **IntelliJ IDEA** | JetBrains 插件市场安装 | 支持 |
| **PyCharm** | 同上 | 支持 |
| **WebStorm** | 同上 | 支持 |
| **Rider** | 同上 | 支持 |

> **扩展 ID 是 `openai.chatgpt`**，别被名字迷惑了，这就是 Codex 的官方 IDE 插件。以 VS Code 为例：按 `Cmd/Ctrl + Shift + X` 打开扩展面板，搜索 `openai.chatgpt`，认准 OpenAI 官方发布后点击 Install，装完左侧活动栏会多出 Codex 的图标。

### 三种审批模式

IDE 插件提供了**三种审批模式**，控制 Codex 的"自主程度"：

| 模式 | 行为 | 适用场景 |
| :--- | :--- | :--- |
| **Chat** | 只聊天，不执行任何代码操作 | 纯技术咨询、方案讨论 |
| **Agent**（默认） | 可以读写文件、运行命令，但每次操作需要你审批 | 日常开发，推荐使用 |
| **Agent Full Access** | 全权委托，Codex 自主执行所有操作 | 你对任务有足够信心，不想逐步审批 |

**我的建议：大多数时候用默认的 Agent 模式就好。** 它既给了 Codex 足够的执行能力，又保留了你的审批权。Agent Full Access 听起来很爽，但如果 Codex 误删了文件或者改错了代码，你可能要花更多时间来修复。等你跟 Codex 配合熟练了、对它在特定项目上的表现有了信心，再考虑用 Full Access 模式处理低风险任务。

**对比 Claude Code：** Claude Code 的 IDE 插件也有类似的权限层级（Plan、Auto Accept 等），但名称和粒度不同。Codex 的三档更简洁直白，Claude Code 的更灵活。如果你两个工具都用，建议都先从"需审批"模式开始，摸清各自的行为边界后再放权。

### 配置共享

IDE 插件与终端 CLI **共享同一份 `config.toml` 配置**。这意味着你在终端里设置的模型偏好、权限模式等，在 IDE 中会自动生效，不用重复配置。

关于 `config.toml` 的详细配置方法，参见 [Codex 配置详解](./14-Codex%20配置详解.md)。

### 从 IDE 发起云端任务

IDE 集成还有一个很实用的能力：**直接在编辑器里发起 Codex Cloud 云端任务**。你可以在 IDE 内选中一段代码或一个文件，描述你想让 Codex 做的事情，然后把任务提交到云端执行。任务运行期间你可以在 IDE 里查看进度，任务完成后可以直接在编辑器里预览 diff 并应用到本地。

这个工作流打通了"本地编辑"和"云端执行"，后面讲 Cloud 的部分会详细展开。

## Codex Cloud：把耗时任务扔到云端

**Codex Cloud** 是 Codex 跟 Claude Code 差异最大的部分。Claude Code 的定位更偏向"本地优先"，而 Codex 从一开始就内建了云端异步执行的能力。

### 它是什么

Codex Cloud 是一个**异步智能体**。每个任务在一个**独立的沙箱环境**中运行，这个沙箱会预加载你的代码仓库。你只需要描述任务，把它提交到云端，然后该干嘛干嘛——泡杯咖啡、处理其他事情、甚至关掉电脑都行。任务完成后，你回来查看结果、预览 diff、决定是否应用到本地。

每个任务通常耗时 **1-30 分钟**，具体取决于任务复杂度。你可以**同时并行运行多个任务**，这是它最大的优势——想象一下，你同时让 Codex 做三件事：重构模块 A、给模块 B 写测试、排查模块 C 的 bug，三个任务在云端并行跑，你只需要最后逐个审查结果。

> 使用 Codex Cloud 需要 **Plus 及以上套餐**。关于套餐详情，参见 [Codex 套餐与定价](./02-Codex%20套餐与定价.md)。

### 核心命令

```bash
# 提交一个云端任务，指定运行环境
codex cloud --env <environment-id> "重构 auth 模块，将回调改为 async/await"
```

其中 `--env` 参数指定你预先配置好的运行环境（包含代码仓库和依赖），确保 Codex 在正确的代码基础上工作。

```bash
# 查看当前所有云端任务
codex cloud list

# 查看最近 5 个任务，以 JSON 格式输出（方便脚本处理）
codex cloud list --limit 5 --json
```

```bash
# 任务完成后，将 diff 应用到本地
codex apply <TASK_ID>
```

`codex apply` 会把云端任务产生的代码变更拉取到你的本地工作区。应用前建议先 review 一下 diff——毕竟这些代码是在你不在场的时候生成的。

### 一个完整的云端任务流程

我来演示一个典型的使用场景：你有一个 Express.js 项目，想把错误处理逻辑统一重构。

```bash
# 第一步：提交任务
codex cloud --env my-express-app "统一所有路由的错误处理，使用 express-async-errors 中间件，并确保所有 async handler 都有 try-catch"
```

提交后终端会返回一个任务 ID，比如 `task_abc123`。

```bash
# 第二步：该干嘛干嘛，过一会儿回来查看进度
codex cloud list
```

输出大概长这样：

```
ID            STATUS      CREATED           DESCRIPTION
task_abc123   completed   10 minutes ago    统一所有路由的错误处理...
task_def456   running     3 minutes ago     给 user service 补充单元测试...
```

```bash
# 第三步：任务完成后，预览并应用 diff
codex apply task_abc123
```

应用前 Codex 会显示所有文件的变更摘要，你可以逐个确认。

### 什么任务适合扔到云端

不是所有任务都适合用 Cloud。以下是我的经验总结：

**适合的任务：**
- 大范围重构（比如统一代码风格、迁移 API 版本）
- 批量写测试
- 代码审查和 bug 排查
- 文档生成

**不适合的任务：**
- 需要频繁交互和即时反馈的开发（用 CLI 或 IDE）
- 涉及本地环境特定配置的任务（云端沙箱环境可能跟你的本地环境有差异）
- 需要访问内网服务或私有 API 的任务

## 推荐工作流：CLI 为主 + IDE 辅助 + Cloud 处理耗时任务

聊了这么多形态，最后给你一个我实际在用的工作流组合：

**日常开发（80% 的时间）：IDE 集成**

打开 VS Code 或 JetBrains IDE，Codex 插件就在旁边。写代码遇到问题随时问，需要重构一段代码直接让 Codex 来，改完在编辑器里看 diff、一键接受。这是效率最高的方式，因为你不需要在不同窗口之间切换。

**自动化和脚本场景（10% 的时间）：终端 CLI**

写 CI/CD 流水线、批量处理文件、或者需要把 Codex 的输出传给其他命令行工具时，用 `codex exec`。CLI 的灵活性是 IDE 插件替代不了的。

**耗时任务和并行处理（10% 的时间）：Codex Cloud**

遇到那种"提交之后要等十几分钟"的大任务，别傻等，直接扔到 Cloud。特别是当你有多个独立任务时，Cloud 的并行能力能帮你节省大量时间。

```bash
# 同时提交三个独立任务，并行执行
codex cloud --env my-project "重构 auth 模块"
codex cloud --env my-project "给 payment 模块补充集成测试"
codex cloud --env my-project "将所有 moment.js 调用迁移到 dayjs"

# 过一会儿回来查看结果
codex cloud list
```

这三个任务在云端同时跑，比一个一个在本地做快得多。

**一句话总结：** IDE 解决"顺手"，CLI 解决"灵活"，Cloud 解决"耗时"。三者配合，才是 Codex 多端协作的完整形态。

## 结语

Codex 的四种使用形态看似各自独立，其实底层能力完全互通——你在 [config.toml 配置](./05-Codex%20常用命令.md)里设置的模型偏好、在 [AGENTS.md](./07-Codex%20记忆与%20AGENTS.md) 里写的项目记忆，在所有形态中都会生效。选择哪种形态，取决于你当前的工作场景，而不是功能差异。

如果你刚开始用 Codex，我的建议是：**先把 IDE 插件装上，日常开发直接用起来**。等你对 Codex 的能力有了感觉之后，再探索 CLI 的自动化能力和 Cloud 的并行处理能力。循序渐进，不要一上来就想把所有形态都用上。

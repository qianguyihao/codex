## 打开终端，这些命令你会天天用到

> Codex 更新很快，如果某个命令的行为跟本文描述的不一致，优先以 `codex --help` 的输出为准。

先不废话，直接上速查表。下面这 10 个命令（终端命令和斜杠命令混合）覆盖了日常 80% 的操作场景，一分钟扫完，心里就有底了：

| 命令 | 在哪里输入 | 作用 |
| :--- | :--- | :--- |
| `codex` | 终端 | 启动交互式 TUI，进入对话界面 |
| `codex exec "提示词"` | 终端 | 非交互模式，跑完就退出，适合脚本和自动化 |
| `codex resume --last` | 终端 | 恢复最近一次的交互会话 |
| `codex doctor` | 终端 | 环境诊断，出问题先跑这个 |
| `/model` | 对话框 | 切换模型 |
| `/clear` | 对话框 | 清空上下文，开始新任务 |
| `/compact` | 对话框 | 压缩对话，腾出 token 空间 |
| `/plan` | 对话框 | 制定执行计划，不直接动手 |
| `@` | 对话框 | 模糊文件搜索，快速引用文件 |
| `!命令` | 对话框 | 直接执行 shell 命令，结果进入上下文 |

如果你学过 [Claude Code 常用命令](../01-Claude%20Code%20使用指南/05-Claude%20Code%20常用命令.md)，会发现很多命令的思路是相通的——但具体的子命令结构和参数设计有不少差异。下面按三大块展开：终端子命令、斜杠命令、键盘快捷键。

## 一、两种命令，先分清楚

跟 Claude Code 一样，Codex 也有**两种命令体系**，输入的位置不一样，新手务必先搞清楚：

- **终端命令**：以 `codex` 开头，在系统终端里输入，用来启动、管理、配置 Codex。
- **斜杠命令**：以 `/` 开头，在 Codex 交互式 TUI 的对话框里输入，用来控制当前会话的行为。

判断方法很简单：`codex xxx` → 终端里敲；`/xxx` → 对话框里敲。

## 二、终端子命令详解

### 2.1 启动与交互：codex / codex exec

最基本的两种启动方式：

```bash
# 交互模式：打开 TUI 界面，像聊天一样使用
codex

# 非交互模式：给一句提示词，跑完输出结果就退出
codex exec "把 src/utils.ts 里的所有 var 替换成 const"
```

`codex exec` 有个别名 `codex e`，效果一样但少打几个字。**非交互模式是 Codex 区别于 Claude Code 的一大亮点**——它天然适合嵌入 CI/CD 流水线、Git Hooks、或者用 shell 脚本批量处理任务。配合 `--json` 标志，输出可以直接被程序解析：

```bash
# 输出机器可读的 JSON 格式，方便脚本消费
codex exec --json "分析这个项目的依赖安全问题"
```

如果你只是想快速完成一个一次性任务、不需要来回对话，`codex exec` 比进入交互模式再退出要高效得多。**我的经验是：能用 exec 搞定的事就别进交互模式。**

### 2.2 会话恢复与分叉：resume / fork

关掉终端不代表会话丢了。Codex 的会话管理比较灵活：

```bash
# 恢复最近一次的交互会话
codex resume --last

# 列出所有历史会话，选一个恢复
codex resume --all

# 恢复指定会话（需要会话 ID）
codex resume abc123

# 非交互会话也能恢复
codex exec resume abc123
```

**分叉（fork）** 是一个很有意思的功能：它从某个历史会话复制一份出来，你可以在副本上继续操作，而不影响原来的会话。场景举个例子——你让 Codex 做了一半重构，想试试另一个方向，又不想丢掉当前进度，这时候 `fork` 就派上用场了：

```bash
# 分叉最近的会话
codex fork --last

# 分叉指定会话
codex fork abc123
```

> 对比 Claude Code：Claude Code 用 `claude -c` 恢复最近会话、`claude -r` 选择历史会话。Codex 把这些拆成了独立的子命令 `resume` 和 `fork`，语义更明确。

### 2.3 云端任务：codex cloud

这是 Codex 的"重型武器"——把任务丢到云端执行，不占用你本地的终端和资源：

```bash
# 在云端环境中执行任务
codex cloud --env my-env-id "重构整个项目的错误处理逻辑"

# 查看正在运行的云端任务
codex cloud list

# 任务完成后，把云端的改动拉回本地
codex apply task-id-xxx
```

云端任务适合那些耗时较长、不需要你盯着看的大型操作。比如全项目范围的代码迁移、大规模重构，丢到云端跑着，你该干嘛干嘛。

### 2.4 诊断与维护

遇到问题别慌，先跑诊断：

```bash
# 生成诊断报告，检查环境配置
codex doctor

# 输出 JSON 格式的诊断信息，方便提 issue 时附上
codex doctor --json

# 只看摘要
codex doctor --summary

# 全量诊断（包含更多细节）
codex doctor --all
```

其他维护命令：

```bash
# 自更新到最新版本
codex update

# 登录和登出
codex login
codex logout

# 检查当前登录状态
codex login status
```

### 2.5 全局标志：给命令"加调料"

全局标志可以跟在任何子命令后面，用来调整行为。这里列出最常用的几个：

| 标志 | 简写 | 作用 |
| :--- | :--- | :--- |
| `--model <model>` | `-m` | 指定模型，如 `-m o3` |
| `--sandbox <mode>` | `-s` | 沙箱模式：`read-only` / `workspace-write` / `danger-full-access` |
| `--ask-for-approval <policy>` | `-a` | 审批策略：`untrusted` / `on-request` / `never` |
| `--cd <path>` | `-C` | 设置工作目录 |
| `--image <path>` | `-i` | 附加图片（可重复使用，附加多张） |
| `--add-dir <path>` | — | 授予额外目录的写权限 |
| `--profile <name>` | `-p` | 加载配置 Profile |
| `--search` | — | 启用实时 Web 搜索 |
| `--oss` | — | 使用本地开源模型（需先安装 Ollama） |
| `--json` | — | 机器可读输出（仅 `exec` 子命令） |
| `--config <key=value>` | `-c` | 覆盖配置值（可重复使用） |

几个值得单独说的：

**`--sandbox`（沙箱模式）** 控制 Codex 对文件系统的访问权限。如果你不确定 Codex 会做什么操作，用 `read-only` 最安全，它只能读不能写。详细的权限模式说明见 [Codex 权限模式与沙箱](./08-Codex%20权限模式与沙箱.md)。

**`--image`** 支持传入图片让 Codex 分析，做 UI 还原、截图 Debug 的时候特别好用：

```bash
# 附加一张设计稿，让 Codex 照着实现
codex -i ./design.png "照着这张设计稿，用 React 实现这个登录页"

# 多张图片就多写几次 -i
codex -i ./before.png -i ./after.png "对比这两张截图，找出 UI 差异"
```

**`--oss`** 可以让 Codex 走本地的 Ollama 模型，完全离线使用，不消耗 API 额度。适合处理敏感代码或者在没有网络的环境下工作。

还有一个特殊标志要提一下：**`--yolo`**（完整写法是 `--dangerously-bypass-approvals-and-sandbox`）。它会跳过所有安全限制和审批确认，让 Codex 自动执行所有操作。**强烈不建议在生产项目中使用**，除非你完全清楚后果并且项目在版本控制下。

### 2.6 其他子命令速览

下面这些命令不是天天用，但需要的时候知道有就行：

| 命令 | 作用 |
| :--- | :--- |
| `codex app [path]` | 打开 Codex 桌面应用 |
| `codex completion <shell>` | 生成 shell 补全脚本（下文详解） |
| `codex mcp add/list/get/remove` | MCP 服务管理，详见 [Codex MCP 扩展](./12-Codex%20MCP%20扩展.md) |
| `codex mcp-server` | 将 Codex 自身作为 MCP Server 运行 |
| `codex plugin marketplace add/list/remove/upgrade` | 插件市场管理，详见 [Codex Plugins 插件](./13-Codex%20Plugins%20插件.md) |
| `codex features list/enable/disable` | 功能标志管理（实验性功能开关） |
| `codex sandbox macos/linux/windows` | 在指定平台的沙箱中运行命令 |
| `codex debug models` | 输出模型目录的 JSON，调试用 |

## 三、斜杠命令详解

进入 Codex 交互式 TUI 之后，输入 `/` 就能看到所有可用的斜杠命令。Codex 的斜杠命令数量接近 **46 个**，比 Claude Code 丰富不少。不用全记，按分类了解即可。

### 3.1 控制类：调整 Codex 的行为

| 命令 | 作用 |
| :--- | :--- |
| `/model` | 切换模型 |
| `/fast on/off/status` | 快速模式开关（牺牲质量换速度） |
| `/plan [objective]` | 制定执行计划，让 Codex 先想后做 |
| `/goal <obj>/pause/resume/clear` | 设置、暂停、恢复、清除目标 |
| `/personality` | 调整 Codex 的回复风格 |
| `/permissions` | 查看和管理权限设置 |

`/plan` 和 `/goal` 是 Codex 的特色功能。`/plan` 相当于 Claude Code 的 Plan Mode——让 Codex 先列出计划，你审核后再执行。`/goal` 则更进一步，可以设定一个持续性的目标，Codex 会围绕这个目标工作，中途你还能暂停和恢复：

```
/goal 把这个 Express 项目迁移到 Fastify，保持所有 API 接口不变
```

### 3.2 会话类：管理对话和上下文

| 命令 | 作用 |
| :--- | :--- |
| `/clear` | 清空对话，开始新任务 |
| `/new` | 新建会话 |
| `/resume` | 恢复历史会话 |
| `/fork` | 分叉当前会话 |
| `/side` 或 `/btw` | 临时切换话题，不影响主线 |
| `/quit` 或 `/exit` | 退出 Codex |

**`/side`（别名 `/btw`）** 值得单独说说。你正在让 Codex 做一个大任务，中途突然想问个无关的小问题（比如"某个 API 怎么用"），又不想打断当前的上下文。这时候用 `/side` 开一个"侧边对话"，问完之后回到主线，上下文完全不受影响。这个设计比 Claude Code 的做法更优雅——在 Claude Code 里，你只能开一个新终端窗口来处理这种场景。

### 3.3 文件与上下文类

| 命令 | 作用 |
| :--- | :--- |
| `/mention <filepath>` | 把指定文件加入上下文 |
| `/ide [explanation]` | 与 IDE 交互 |
| `/diff` | 查看当前会话产生的所有改动 |
| `/copy` | 复制最近的输出到剪贴板 |

`/diff` 特别实用——做了一堆修改之后，想一眼看全整个会话改了什么，比自己去 `git diff` 更方便，因为它只显示 Codex 在本次会话中产生的改动。

### 3.4 配置与显示类

| 命令 | 作用 |
| :--- | :--- |
| `/vim` | 切换 Vim 编辑模式 |
| `/keymap` | 查看/修改键位映射 |
| `/statusline` | 配置状态栏显示 |
| `/title` | 设置会话标题 |
| `/theme` | 切换主题 |
| `/raw [on/off]` | 原始模式，显示未格式化的输出 |

### 3.5 功能与工具类

| 命令 | 作用 |
| :--- | :--- |
| `/experimental` | 启用/关闭实验性功能 |
| `/memories` | 管理记忆，详见 [Codex 记忆与 AGENTS.md](./07-Codex%20记忆与%20AGENTS.md) |
| `/skills` | 管理技能，详见 [Codex Skills 技能](./11-Codex%20Skills%20技能.md) |
| `/plugins` | 管理插件 |
| `/apps` | 管理应用 |
| `/mcp [verbose]` | 查看 MCP 连接状态 |
| `/hooks` | 管理钩子，详见 [Codex Hooks 钩子](./10-Codex%20Hooks%20钩子.md) |

### 3.6 审批与审查类

| 命令 | 作用 |
| :--- | :--- |
| `/approve` | 批准 Codex 待执行的操作 |
| `/review` | 审查当前改动 |
| `/status` | 查看当前任务状态 |

### 3.7 系统类

| 命令 | 作用 |
| :--- | :--- |
| `/debug-config` | 查看当前配置的调试信息 |
| `/ps` | 查看后台进程 |
| `/stop` 或 `/clean` | 停止后台任务 |
| `/agent` | 管理子代理 |
| `/feedback` | 提交反馈 |
| `/logout` | 登出 |
| `/init` | 初始化项目配置（生成 AGENTS.md） |
| `/compact` | 压缩对话上下文 |
| `/sandbox-add-read-dir <path>` | 给沙箱添加读取目录权限 |

> 小技巧：在对话框里敲 `/`，命令列表会自动弹出，支持模糊搜索。比如你只记得跟"模型"有关，输入 `/mod` 就能筛出 `/model`。不用死记硬背。

## 四、键盘快捷键

Codex 的 TUI 界面支持丰富的快捷键操作，熟练掌握几个高频的，效率能翻倍：

| 快捷键 | 作用 |
| :--- | :--- |
| `Ctrl + C` 或 `/exit` | 关闭会话 |
| `Ctrl + O` 或 `/copy` | 复制最近的输出到剪贴板 |
| `Ctrl + L` | 清屏（不清上下文，只是视觉上清爽一下） |
| `Ctrl + R` | 搜索提示词历史 |
| `Ctrl + G` | 打开外部编辑器，撰写长提示词 |
| `Tab` | 排队跟进文本或命令 |
| `↑` / `↓` | 导航历史草稿 |
| `Esc Esc`（双击） | 编辑上一条用户消息 |
| `@` | 模糊文件搜索 |
| `!` 前缀 | 直接执行 shell 命令 |

几个值得展开说的：

**`Ctrl + G`（打开编辑器）** 是写复杂提示词的利器。当你要给 Codex 一段很长的需求描述，在单行输入框里写很痛苦，按 `Ctrl + G` 会弹出你系统默认的编辑器（Vim、VS Code 等），写好保存退出就自动发送了。

**`Ctrl + R`（搜索历史）** 跟 shell 里的 `Ctrl + R` 一样的思路——你之前发过的提示词都可以搜索和复用。比如上周写过一段很好用的重构 prompt，这周想再用，`Ctrl + R` 输入几个关键词就能找到。

**`Esc Esc`（双击 Escape）** 可以回去编辑你上一条发出去的消息。发现 prompt 写错了一个字、或者想补充一个约束条件，不用重新写一遍，双击 Escape 直接改。

**`@`（文件搜索）和 `!`（执行命令）** 前面已经提过，这里强调一下：它们不是快捷键，而是**输入前缀**，直接在对话框里打就行。

## 五、Vim 模式

如果你是 Vim 用户，Codex 内置了 Vim 模式支持。开启方式有两种：

**方式一：在对话框里临时切换**

```
/vim
```

每次启动都要手动开。

**方式二：在配置文件中默认启用（推荐）**

在 `config.toml` 里加一行：

```toml
[tui]
vim_mode_default = true  # 启动 Codex 时默认进入 Vim 模式
```

开启后，对话框里的文本编辑就支持 Vim 的模式切换（Normal / Insert / Visual）和常用操作了，包括文本对象编辑（`ciw`、`da"` 这些）。

Vim 模式下的键绑定分三个上下文：`vim_normal`、`vim_operator`、`vim_text_object`，如果你想自定义键位映射，需要分别针对这三个上下文配置。

> 如果你不是 Vim 用户，这个功能完全可以忽略。用默认的编辑方式就好。

## 六、Shell 补全

每次输入 `codex` 命令都要手打子命令和标志，累不累？配置一下 shell 补全，按 Tab 就能自动补全命令、参数、甚至文件路径。

Codex 支持五种 shell 的补全脚本生成：

```bash
# 生成 Bash 补全脚本
codex completion bash

# 生成 Zsh 补全脚本
codex completion zsh

# 生成 Fish 补全脚本
codex completion fish

# 生成 PowerShell 补全脚本
codex completion powershell

# 生成 Elvish 补全脚本
codex completion elvish
```

以 Zsh 为例，配置方法：

```bash
# 把补全脚本写入文件
codex completion zsh > ~/.codex-completion.zsh

# 在 .zshrc 里加载它
echo 'source ~/.codex-completion.zsh' >> ~/.zshrc

# 重新加载配置
source ~/.zshrc
```

配置好之后，在终端里输入 `codex` 然后按 Tab，子命令列表就自动弹出来了。再输入 `codex exec --` 按 Tab，可用的标志也会列出来。**建议第一次安装 Codex 就把这个配好，后续使用体验会好很多。**

## 七、跟 Claude Code 命令体系的核心差异

如果你已经熟悉 Claude Code，下面这张对比表可以帮你快速切换思维：

| 场景 | Claude Code | Codex |
| :--- | :--- | :--- |
| 启动交互模式 | `claude` | `codex` |
| 非交互执行 | `claude -p "prompt"` | `codex exec "prompt"` |
| 恢复最近会话 | `claude -c` | `codex resume --last` |
| 选择历史会话 | `claude -r` | `codex resume --all` |
| 分叉会话 | 不支持 | `codex fork` |
| 侧边对话 | 开新终端窗口 | `/side` 或 `/btw` |
| 云端执行 | 不支持 | `codex cloud` |
| 环境诊断 | `claude doctor` | `codex doctor` |
| 项目初始化生成文件 | `/init` → CLAUDE.md | `/init` → AGENTS.md |
| 计划模式 | `Shift + Tab` 切换 | `/plan` 命令 |
| 使用本地模型 | 不支持 | `--oss`（通过 Ollama） |

能看出来，Codex 在会话管理（fork、side）和执行模式（exec、cloud）上比 Claude Code 多了不少能力。但 Claude Code 的命令更简洁直觉——`claude -c` 比 `codex resume --last` 好记得多。两者的设计哲学不同：Claude Code 追求极简，Codex 追求功能全面。

## 结语

命令不在多，够用就好。日常使用中，`codex` / `codex exec` 启动、`/clear` 和 `/compact` 管理上下文、`@` 引用文件、`Ctrl + G` 写长提示词——把这几个用熟，你就已经能高效工作了。

剩下的那些命令和标志，遇到具体场景再查就行。记不住也没关系，`codex --help` 和对话框里的 `/` 随时能帮你。

关于会话管理的进阶策略（什么时候该 `/clear`、什么时候该 `/compact`、多任务怎么切换），详见下一篇 [Codex 会话管理](./06-Codex%20会话管理.md)。

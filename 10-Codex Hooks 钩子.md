## 从一个真实场景说起

假设你正在用 Codex 开发一个线上项目，它准备执行一条 shell 命令。你心里有点不踏实——万一它来一句 `rm -rf /`，后果不堪设想。你当然可以把[权限模式](./08-Codex%20权限模式与沙箱.md)设成 suggest，每条命令都手动审批，但这也太累了。

你真正想要的是：**让 Codex 在执行命令之前，自动帮你检查一下命令是否安全，危险的直接拦掉，安全的自动放行。**

这就是 **Hooks（钩子）** 干的事。

Hooks 是你预先写好的脚本，挂在 Codex 工作流程的关键节点上。当 Codex 运行到这个节点时，你的脚本会自动触发——可以检查、可以拦截、可以做善后，完全由你定义。

> 如果你学过 [Claude Code 的 Hooks](../01-Claude%20Code%20使用指南/10-Claude%20Code%20的%20Hooks%20钩子.md)，会发现两者的设计思路相似：都是在 AI 工作流中插入自定义逻辑。但 Codex 的 Hooks 在事件种类、配置格式、信任机制上都有自己的一套，不能混为一谈。

## 一、10 种生命周期事件

Hooks 的核心是「事件」——你告诉 Codex：当某个事件发生时，替我跑一段脚本。

Codex 提供了 **10 种生命周期事件**，比 Claude Code 的事件种类更多、粒度更细。下面按工作流程的先后顺序列出：

| 事件名 | 触发时机 | 可过滤条件 | 典型用途 |
| :--- | :--- | :--- | :--- |
| `SessionStart` | 会话开始 | `startup` / `resume` / `clear` / `compact` | 注入项目上下文、初始化环境 |
| `UserPromptSubmit` | 用户提交提示词 | — | 预处理或审查用户输入 |
| `SubagentStart` | 子代理启动 | 代理类型 | 为子代理注入额外指令 |
| `PreToolUse` | 工具执行前 | 工具名（`Bash`、`Edit`、`mcp__*` 等） | **拦截危险操作**（最常用） |
| `PermissionRequest` | 需要用户审批时 | 工具名 | 自动审批或自动拒绝 |
| `PostToolUse` | 工具执行后 | 工具名 | 自动格式化、自动测试 |
| `PreCompact` | 对话压缩前 | `manual` / `auto` | 压缩前保存关键信息 |
| `PostCompact` | 对话压缩后 | `manual` / `auto` | 压缩后恢复上下文 |
| `SubagentStop` | 子代理结束 | 代理类型 | 收集子代理的执行结果 |
| `Stop` | 回合结束 | — | 生成摘要、发送通知 |

其中 `PreToolUse` 和 `PostToolUse` 是日常使用频率最高的两个。如果你只记一件事，记住这个：**PreToolUse 能拦截操作，PostToolUse 能善后处理。**

和 Claude Code 相比，Codex 多出了几个独有事件：

- **`PermissionRequest`**：在权限弹窗出现前触发，可以让钩子自动做出审批决定，省去手动点击。Claude Code 没有这个独立事件，它的 `PreToolUse` 承担了类似职责。
- **`SubagentStart` / `SubagentStop`**：专门针对子代理的启动和结束。Codex 的多代理架构更复杂，所以需要这两个事件来精细控制。
- **`PreCompact` / `PostCompact`**：对话压缩前后的钩子。如果你在上下文中塞了重要信息（比如通过 `SessionStart` 注入的项目规范），可以在压缩后重新注入，避免信息丢失。

## 二、配置方式：JSON 和 TOML

Codex 支持两种配置格式：**JSON** 和 **TOML**。这一点跟 Claude Code 不同——Claude Code 只用 JSON（写在 `settings.json` 里），而 Codex 给了你选择。

### 配置文件的优先级

Codex 的 Hooks 配置有四个来源，优先级从高到低：

| 优先级 | 配置位置 | 适合场景 |
| :--- | :--- | :--- |
| 1（最高） | `~/.codex/hooks.json` 或 `~/.codex/config.toml` | 个人全局规则 |
| 2 | `<项目>/.codex/hooks.json` 或 `<项目>/.codex/config.toml` | 团队共享规则，提交到 Git |
| 3 | 插件包内的 `hooks/hooks.json` | 插件自带的钩子 |
| 4（最低） | 企业级 `requirements.toml` | 公司统一的安全策略（受管钩子） |

> 注意优先级顺序：**用户级高于项目级**。这意味着你个人的安全规则可以覆盖项目的配置，保证你自己的底线不会被团队配置绕过。Claude Code 的优先级顺序也是用户级高于项目级，这一点两者一致。

### JSON 格式

如果你习惯 JSON，配置写在 `hooks.json` 里：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/check-safety.py",
            "commandWindows": "py -3 C:\\path\\check-safety.py",
            "statusMessage": "正在检查命令安全性",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

几个关键字段：

- **`matcher`**：正则表达式，匹配触发钩子的工具名。`^Bash$` 表示精确匹配 Bash 工具。
- **`command`**：要执行的脚本路径（macOS / Linux）。
- **`commandWindows`**：Windows 下的脚本路径。如果你的团队有跨平台需求，两个都写上。
- **`statusMessage`**：钩子执行时在界面上显示的提示文字，方便你知道钩子正在工作。
- **`timeout`**：超时时间（秒）。钩子脚本如果卡住了，超过这个时间会被强制终止。**建议设置 30 秒以内**，避免钩子挂了导致 Codex 卡死。

### TOML 格式（推荐）

TOML 的可读性比 JSON 好很多，尤其是当钩子数量增加之后。**如果你的项目已经在用 `config.toml` 管理 Codex 配置，我推荐把 Hooks 也写在 TOML 里**，保持配置格式统一。

```toml
# 拦截危险的 Bash 命令
[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = "/path/to/check-safety.py"
timeout = 30
statusMessage = "正在检查命令安全性"
```

同样的逻辑，TOML 写起来更紧凑、不容易丢逗号和括号。JSON 格式稍不注意就多一个逗号或少一个大括号，排查起来很痛苦。

> 如果你不确定选哪个格式，直接用 TOML。不会错。

## 三、钩子的输入和输出

### 钩子接收什么信息

当事件触发时，Codex 会通过**标准输入（stdin）**把上下文信息以 JSON 格式传给你的脚本。无论你用什么语言写钩子（Bash、Python、Node.js 都行），都是从 stdin 读取 JSON。

每个钩子都会收到这些通用字段：

```json
{
  "session_id": "sess_abc123",
  "transcript_path": "/tmp/codex/transcripts/sess_abc123.json",
  "cwd": "/Users/you/my-project",
  "hook_event_name": "PreToolUse",
  "model": "o3",
  "permission_mode": "auto-edit"
}
```

| 字段 | 含义 |
| :--- | :--- |
| `session_id` | 当前会话的唯一 ID |
| `transcript_path` | 完整对话记录的文件路径 |
| `cwd` | 当前工作目录 |
| `hook_event_name` | 触发的事件名 |
| `model` | 当前使用的模型 |
| `permission_mode` | 当前的权限模式 |

除了通用字段，不同事件还会带上事件特有的信息。比如 `PreToolUse` 会额外带上 `tool_name` 和 `tool_input`，`SessionStart` 会带上 `trigger`（区分是首次启动还是恢复会话）。

### 钩子怎么控制后续行为

这是 Hooks 最强大的部分——你的脚本不只能"旁观"，还能"干预"。Codex 根据你脚本的输出和退出码来决定下一步怎么做：

**方式一：通过 JSON 输出控制**

你的脚本把一段 JSON 输出到 stdout，Codex 会解析并执行：

```json
{
  "continue": false,
  "stopReason": "检测到不安全的操作，已终止"
}
```

这会直接终止当前处理流程。

```json
{
  "permissionDecision": "deny"
}
```

这会拒绝当前工具的执行。

```json
{
  "permissionDecision": "allow",
  "updatedInput": { "command": "ls -la --color" }
}
```

这不仅允许执行，还**修改了工具的输入参数**。比如你可以在用户的命令后面自动追加安全参数，或者替换掉危险的部分。这个能力 Claude Code 的 Hooks 也有（通过 `allow` + 修改输入），但 Codex 的 `updatedInput` 字段更直观。

**方式二：通过退出码控制**

如果你不想输出 JSON，也可以用退出码来表达意图：

| 退出码 | 含义 |
| :--- | :--- |
| `0`（无输出） | 放行，不干预 |
| `0`（有 JSON 输出） | 按 JSON 内容执行 |
| `2` | 拒绝执行，stderr 的第一行作为拒绝理由 |
| 其他非 0 | 非阻塞警告，工具照常执行 |

退出码 `2` 是个快捷方式：不用组装 JSON，只需要 `echo "理由" >&2 && exit 2` 就能拦截操作。写简单的 Bash 钩子时特别方便。

**方式三：PostToolUse / Stop / SubagentStop 的阻止**

在 `PostToolUse`、`Stop`、`SubagentStop` 这三个事件中，钩子还支持一种特殊的输出格式：

```json
{
  "decision": "block",
  "reason": "代码格式化失败，请检查 Prettier 配置"
}
```

这会阻止后续流程继续进行，并把原因反馈给 Codex。

## 四、实战示例：用 PreToolUse 拦截危险命令

学了这么多概念，来看一个完整的、可以直接用的实战示例。

我们要实现的效果：**Codex 每次执行 Bash 命令前，自动检查命令中是否包含危险操作（`rm -rf`、`drop database`、`git push --force` 等），如果包含就拦截。**

### 第一步：创建钩子脚本

在项目根目录下创建 `.codex/hooks/` 目录，然后新建 `block-dangerous.sh`：

```bash
#!/usr/bin/env bash
# .codex/hooks/block-dangerous.sh
# 功能：拦截危险的 Bash 命令

# 从 stdin 读取 Codex 传来的 JSON，提取要执行的命令
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // empty')

# 如果没有提取到命令，直接放行
if [ -z "$COMMAND" ]; then
  exit 0
fi

# 定义危险命令的匹配模式
DANGEROUS_PATTERNS=(
  "rm -rf"
  "rm -fr"
  "drop database"
  "drop table"
  "git push.*--force"
  "git push.*-f"
  "chmod 777"
  "> /dev/sda"
  "mkfs"
)

# 逐个检查
for pattern in "${DANGEROUS_PATTERNS[@]}"; do
  if echo "$COMMAND" | grep -qiE "$pattern"; then
    # 匹配到危险命令，通过退出码 2 拦截
    echo "检测到危险命令模式 [$pattern]，已自动拦截。原始命令：$COMMAND" >&2
    exit 2
  fi
done

# 没有匹配到危险命令，放行
exit 0
```

### 第二步：给脚本加执行权限

```bash
chmod +x .codex/hooks/block-dangerous.sh
```

### 第三步：添加配置

在 `.codex/config.toml` 中添加（如果文件不存在就新建一个）：

```toml
# 拦截危险的 Bash 命令
[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = ".codex/hooks/block-dangerous.sh"
timeout = 10
statusMessage = "安全检查中"
```

配置完成。现在当 Codex 想执行 `rm -rf /tmp/old-files` 时，钩子会自动拦截，Codex 会收到拦截理由并换用更安全的方式。

### 进阶：用 Python 写更复杂的钩子

Bash 脚本适合简单的模式匹配。如果你的检查逻辑比较复杂（比如要解析 SQL 语句、检查文件路径白名单），用 Python 更顺手：

```python
#!/usr/bin/env python3
"""
.codex/hooks/check-safety.py
功能：检查 Bash 命令是否安全，支持白名单和黑名单
"""
import sys
import json
import re

# 从 stdin 读取 Codex 传来的 JSON
input_data = json.load(sys.stdin)
command = input_data.get("tool_input", {}).get("command", "")

if not command:
    sys.exit(0)  # 没有命令，放行

# 黑名单：匹配到任何一个就拦截
BLACKLIST = [
    r"rm\s+-(rf|fr)",
    r"drop\s+(database|table)",
    r"git\s+push\s+.*(-f|--force)",
    r">\s*/dev/sd[a-z]",
]

for pattern in BLACKLIST:
    if re.search(pattern, command, re.IGNORECASE):
        # 输出 JSON 格式的拦截指令
        result = {
            "permissionDecision": "deny",
            "reason": f"命令匹配到危险模式 [{pattern}]，已拦截"
        }
        json.dump(result, sys.stdout)
        sys.exit(0)

# 安全，放行
sys.exit(0)
```

记得给 Python 脚本也加上执行权限：`chmod +x .codex/hooks/check-safety.py`。

## 五、更多实用场景

除了拦截危险命令，Hooks 还有很多实际用途。下面列几个我觉得比较值得尝试的场景。

### 场景一：改完代码自动跑 lint

每次 Codex 用 `Edit` 或 `apply_patch` 修改了文件，自动跑一遍 ESLint：

```toml
[[hooks.PostToolUse]]
matcher = "Edit|apply_patch"

[[hooks.PostToolUse.hooks]]
type = "command"
command = ".codex/hooks/auto-lint.sh"
timeout = 30
statusMessage = "正在检查代码规范"
```

对应的脚本 `.codex/hooks/auto-lint.sh`：

```bash
#!/usr/bin/env bash
# 从 stdin 读取 JSON，提取被修改的文件路径
FILE_PATH=$(cat | jq -r '.tool_input.file_path // .tool_input.path // empty')

# 只对 JS/TS 文件做 lint
if echo "$FILE_PATH" | grep -qE '\.(js|ts|jsx|tsx)$'; then
  npx eslint --fix "$FILE_PATH" 2>/dev/null
fi

exit 0
```

### 场景二：会话启动时注入项目信息

每次启动 Codex 会话，自动把 Git 分支、最近的 commit 信息注入到上下文中：

```toml
[[hooks.SessionStart]]
# SessionStart 不需要 matcher

[[hooks.SessionStart.hooks]]
type = "command"
command = ".codex/hooks/inject-context.sh"
timeout = 10
statusMessage = "加载项目信息"
```

```bash
#!/usr/bin/env bash
# .codex/hooks/inject-context.sh
BRANCH=$(git rev-parse --abbrev-ref HEAD 2>/dev/null || echo "未知")
LAST_COMMIT=$(git log --oneline -1 2>/dev/null || echo "无提交记录")
TODO_COUNT=$(grep -r "TODO" src/ 2>/dev/null | wc -l | tr -d ' ')

# 输出 JSON，Codex 会把 additionalContext 注入到上下文中
jq -n \
  --arg branch "$BRANCH" \
  --arg commit "$LAST_COMMIT" \
  --arg todos "$TODO_COUNT" \
  '{
    hookSpecificOutput: {
      hookEventName: "SessionStart",
      additionalContext: "当前分支：\($branch) | 最近提交：\($commit) | TODO 数量：\($todos)"
    }
  }'
```

### 场景三：自动审批安全的权限请求

`PermissionRequest` 事件可以让你自动审批那些你信任的操作，省去反复手动确认的麻烦：

```toml
[[hooks.PermissionRequest]]
matcher = "^Bash$"

[[hooks.PermissionRequest.hooks]]
type = "command"
command = ".codex/hooks/auto-approve.sh"
timeout = 5
```

```bash
#!/usr/bin/env bash
# .codex/hooks/auto-approve.sh
# 对只读命令自动放行，其他命令让用户自己决定
COMMAND=$(cat | jq -r '.tool_input.command // empty')

# 定义安全的只读命令模式
SAFE_PATTERNS="^(ls|cat|head|tail|grep|find|wc|echo|pwd|git status|git log|git diff)"

if echo "$COMMAND" | grep -qE "$SAFE_PATTERNS"; then
  echo '{"permissionDecision": "allow"}' 
  exit 0
fi

# 其他命令不做决定，交给用户
exit 0
```

## 六、信任机制

安全问题不得不聊。想想看：如果有人在一个开源项目的 `.codex/hooks.json` 里塞了一段恶意脚本，你 clone 下来一用 Codex，钩子就自动执行了——这是很危险的。

Codex 为此设计了一套**信任机制**。

### 信任审核流程

当 Codex 检测到新的或修改过的钩子时，不会直接执行，而是会提示你审核：

1. **首次遇到钩子**：Codex 会暂停并展示钩子的内容，问你是否信任。
2. **通过 `/hooks` 命令审核**：在 Codex 交互界面中输入 `/hooks`，可以查看所有待审核的钩子，逐个确认。
3. **信任基于哈希值**：Codex 会记录你信任的钩子内容的哈希值。如果钩子内容被修改，哈希值变了，Codex 会要求你重新审核。

这意味着：**钩子不是"信任一次就永远信任"，每次内容变更都需要重新确认。**

### 一次性绕过信任检查

在某些场景下（比如你自己在调试钩子，反复修改反复测试），每次都要重新信任会很烦。可以用这个启动参数跳过信任检查：

```bash
codex --dangerously-bypass-hook-trust
```

参数名里有 `dangerously`（危险地）——这是故意的，提醒你**只在你完全信任当前环境时才用**。

### 插件钩子的特殊处理

通过[插件](./13-Codex%20Plugins%20插件.md)安装的钩子，Codex 会提供两个额外的环境变量：

| 环境变量 | 含义 |
| :--- | :--- |
| `PLUGIN_ROOT` | 插件的安装目录 |
| `PLUGIN_DATA` | 插件的数据目录（用于持久化存储） |

这让插件的钩子脚本可以找到自己的资源文件和数据，不需要硬编码路径。

### 企业级受管钩子

如果你在公司用 Codex，IT 部门可能会通过 `requirements.toml` 下发强制执行的钩子（比如"所有 SQL 操作必须经过安全审查"）。这种受管钩子的优先级最低，但**不能被用户或项目级配置覆盖或禁用**——它是强制的安全底线。

## 七、Codex Hooks 与 Claude Code Hooks 对比

如果你之前用过 Claude Code 的 Hooks，这张对比表帮你快速切换思维：

| 对比维度 | Codex | Claude Code |
| :--- | :--- | :--- |
| 事件数量 | 10 种 | 约 5-6 种 |
| 独有事件 | `PermissionRequest`、`SubagentStart/Stop`、`PreCompact/PostCompact` | `Notification`、`SessionEnd` |
| 配置格式 | JSON 或 TOML | 仅 JSON |
| 配置文件 | `hooks.json` 或 `config.toml` | `settings.json` |
| matcher 语法 | 正则表达式 | 正则表达式（一致） |
| 信任机制 | 有，基于哈希值，需 `/hooks` 审核 | 无独立信任机制 |
| 插件钩子 | 支持，有 `PLUGIN_ROOT` / `PLUGIN_DATA` 环境变量 | 无插件体系 |
| 跨平台 | `command` + `commandWindows` 分别配置 | 仅 `command` |
| 输入修改 | `updatedInput` 字段 | 类似，通过 `allow` + 修改输入 |

最大的区别有三个：

1. **配置格式**：Codex 支持 TOML，写起来更舒服。Claude Code 只能用 JSON，配置多了容易眼花。
2. **信任机制**：Codex 有完善的信任审核流程，Claude Code 在这方面相对宽松。如果你的团队对安全要求高，Codex 的信任机制是个加分项。
3. **事件粒度**：Codex 的事件更细（比如 `PermissionRequest` 单独出来），适合需要精细控制的场景。Claude Code 的事件更精简，上手门槛低一些。

## 八、调试钩子的几个技巧

钩子写好了不生效？跑起来报错？这里给几个排查思路。

**1. 先单独测试脚本**

不要直接在 Codex 里测。先手动模拟 Codex 的输入，单独跑一下你的脚本：

```bash
# 模拟 PreToolUse 事件，测试钩子脚本
echo '{"tool_input":{"command":"rm -rf /tmp/test"},"hook_event_name":"PreToolUse"}' \
  | bash .codex/hooks/block-dangerous.sh
echo "退出码: $?"
```

如果脚本本身就报错，问题出在脚本逻辑上，跟 Codex 配置无关。

**2. 检查执行权限**

最常见的低级错误：忘了给脚本加 `chmod +x`。

```bash
# 批量检查权限
ls -la .codex/hooks/
```

**3. 检查 jq 是否安装**

很多钩子脚本依赖 `jq` 来解析 JSON。如果你的环境没装 jq：

```bash
# macOS
brew install jq

# Ubuntu / Debian
sudo apt install jq
```

**4. 用 statusMessage 确认钩子是否触发**

在配置中加上 `statusMessage`，钩子触发时你能在 Codex 界面上看到提示文字。如果什么都没显示，说明钩子根本没有被触发——检查 `matcher` 是否写对了。

**5. 注意 timeout 设置**

钩子卡住是最难排查的问题。如果你的脚本里有网络请求或者耗时操作，一定要设置合理的 `timeout`。默认情况下，没有设置 timeout 的钩子可能会让 Codex 一直等下去。

## 结语

Hooks 是 Codex 自动化体系的核心拼图。有了它，你可以把重复性的检查、格式化、上下文注入等工作全部自动化，把精力集中在真正需要人类判断的事情上。

从实际使用的角度，我的建议是：**先从一个简单的 PreToolUse 钩子开始**（比如本文的危险命令拦截示例），跑通之后再逐步扩展到其他事件。不要一上来就把 10 个事件全配满——大多数项目用到 `PreToolUse`、`PostToolUse`、`SessionStart` 这三个就够了。

下一篇我们聊 [Codex Skills 技能](./11-Codex%20Skills%20技能.md)，看看怎么把常用的工作流打包成可复用的技能模块。

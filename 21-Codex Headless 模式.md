## 不想盯着终端时，怎么办
前面所有文章讲的都是"你坐在终端前，跟 Codex 一问一答"的交互式用法。但现实中有很多场景，你并不想——也不需要——一直盯着终端。

比如：你想在 CI 流水线里调用 Codex 做代码分析、想用 Shell 脚本批量处理一堆文件、想在 Git Hook 里自动生成提交信息。这些场景的共同点是：**没有人在键盘前等着输入，Codex 必须自己跑完整个流程。**

这就是 Headless 模式要解决的问题。

## 一、一句话理解 Headless 模式

交互模式下，你启动 `codex`，进入 TUI 对话界面，一轮轮地聊。

Headless 模式下，你用 **`codex exec`** 把任务一次性丢给 Codex，它处理完后直接把结果输出到终端，然后退出。**没有对话界面，没有来回交互，跑完就走。**

```bash
# 交互模式（默认）
codex

# Headless 模式
codex exec "帮我分析 src/auth/ 模块的架构"
```

你可以把交互模式想象成"面对面开会"，而 Headless 模式就是"发一封邮件，等回复"。

> 对比 Claude Code：Claude Code 的 Headless 模式用 `claude -p "prompt"` 启动，Codex 用 `codex exec "prompt"`。`exec` 还有个简写 `codex e`。

## 二、基本用法

### 最简单的用法

```bash
codex exec "这个项目用了什么技术栈？"
```

Codex 会读取当前目录的项目文件，分析后把结果直接打印到终端，然后退出。

### 管道输入：把数据喂给它

Headless 模式支持标准的 Unix 管道，你可以把任意内容通过 `|` 传给它：

```bash
# 把构建错误喂给 Codex 分析
cat build-error.txt | codex exec "简要解释这个构建错误的根本原因"

# 让它审查当前的 Git diff
git diff main | codex exec "审查这些改动，报告潜在问题"

# 分析测试失败日志
npm test 2>&1 | codex exec "分析哪些测试失败了，给出修复建议"
```

### 输出重定向：把结果存起来

既然输出到终端，自然也可以重定向到文件：

```bash
codex exec "生成这个项目的 API 文档" > api-doc.md
```

管道输入 + 输出重定向组合起来，就能把 Codex 当成一个"智能命令行工具"嵌入任何脚本。

## 三、JSON 输出

默认输出纯文本，但在脚本场景下你往往需要结构化数据。用 `--json` 参数切换到 JSON 输出：

```bash
codex exec --json "分析代码复杂度"
```

返回的 JSON 里包含这些关键信息：

- Codex 的文本回复
- 会话 ID（可用于后续恢复对话）
- 本次调用的 token 消耗

用 `jq` 提取你需要的字段：

```bash
# 只拿文本结果
codex exec --json "总结这个项目" | jq -r '.result'

# 查看 token 消耗
codex exec --json "审查代码" | jq '.usage'
```

`--json` 在 CI/CD 场景下特别有用——你可以解析 JSON 来判断 Codex 的输出是否满足某个条件，然后决定流水线的下一步。

## 四、常用标志

`codex exec` 支持大部分全局标志，下面列出最常用的组合：

| 标志 | 作用 | 示例 |
| :--- | :--- | :--- |
| `--json` | 输出 JSON 格式 | `codex exec --json "分析项目"` |
| `-m <model>` | 指定模型 | `codex exec -m o4-mini "快速分析"` |
| `-a never` | 无需审批（自动化必备） | `codex exec -a never "生成文档"` |
| `-i <path>` | 附加图片 | `codex exec -i error.png "分析这个报错"` |
| `-s <mode>` | 沙箱模式 | `codex exec -s read-only "分析代码"` |
| `-C <path>` | 设置工作目录 | `codex exec -C /path/to/project "..."` |
| `-p <name>` | 使用 Profile | `codex exec -p auto "..."` |
| `--search` | 启用 Web 搜索 | `codex exec --search "最新的 React 19 有什么变化"` |

**自动化场景的标准组合：**

```bash
codex exec -a never -s workspace-write --json "你的任务"
```

`-a never` 不弹审批、`-s workspace-write` 在沙箱内可写、`--json` 方便脚本解析。这个组合覆盖了绝大多数自动化需求。

## 五、实战场景

### 场景一：自动生成提交信息

```bash
#!/bin/bash
# 根据 staged 改动自动生成提交信息
MSG=$(git diff --cached | codex exec "根据这些改动生成一条简洁的英文提交信息，只输出信息本身，不要任何解释")
git commit -m "$MSG"
```

### 场景二：批量代码分析

```bash
#!/bin/bash
# 批量分析每个 API 路由文件的安全性
for file in src/api/handlers/*.ts; do
  echo "=== Analyzing: $file ==="
  codex exec -s read-only "分析 $file 中可能存在的安全漏洞，列出具体行号和风险等级"
  echo ""
done
```

### 场景三：作为 Git Hook 使用

把 Codex 嵌入 pre-commit hook，每次提交前自动审查改动：

```bash
#!/bin/bash
# .git/hooks/pre-commit

# 让 Codex 审查即将提交的改动
RESULT=$(git diff --cached | codex exec --json -a never -s read-only \
  "审查这些代码改动，如果发现严重的安全问题或明显的 bug，输出 BLOCK，否则输出 PASS")

if echo "$RESULT" | grep -q "BLOCK"; then
  echo "Codex 发现了问题，请审查后再提交。"
  echo "$RESULT"
  exit 1
fi

exit 0
```

### 场景四：集成到 Makefile

```makefile
# Makefile
.PHONY: docs analyze

docs:
	codex exec -a never "生成这个项目的 API 文档，输出 Markdown 格式" > docs/api.md

analyze:
	codex exec -a never -s read-only --json "分析项目的代码质量，给出改进建议" > reports/quality.json
```

## 六、跟交互模式的对比

| 对比维度 | 交互模式（`codex`） | Headless 模式（`codex exec`） |
| :--- | :--- | :--- |
| 界面 | TUI 对话界面 | 无界面，纯命令行输入输出 |
| 交互 | 多轮对话，可以来回调整 | 单次输入、单次输出 |
| 审批 | 按审批策略弹窗确认 | 通常设为 `-a never` 自动放行 |
| 输出格式 | 格式化的 Markdown 渲染 | 纯文本或 JSON |
| 适用场景 | 日常开发、复杂任务 | 自动化脚本、CI/CD、Git Hook |
| 会话恢复 | 支持 `codex resume` | 可通过会话 ID 恢复 |

**判断标准：需要来回对话的任务用交互模式，一次性搞定的任务用 Headless 模式。**

## 七、跟 Claude Code 的对比

| 对比维度 | Codex | Claude Code |
| :--- | :--- | :--- |
| 启动方式 | `codex exec "prompt"` | `claude -p "prompt"` |
| 简写 | `codex e` | 无简写 |
| JSON 输出 | `--json` | `--output-format json` |
| 流式 JSON | 不支持 | `--output-format stream-json` |
| 结构化输出 | 不支持 | `--json-schema` |
| 恢复会话 | 通过会话 ID | `--resume` |
| 管道输入 | 支持 | 支持（10MB 限制） |

Claude Code 在 Headless 模式的功能上稍微丰富一些——支持流式 JSON 输出和 JSON Schema 约束输出格式。但 Codex 的 `exec` 子命令语义更直观，而且结合 `codex exec resume` 可以在非交互模式下恢复之前的会话。

## 结语

Headless 模式把 Codex 从一个"交互式助手"变成了一个"可编程的命令行工具"。结合 Shell 脚本、Git Hooks、CI/CD 流水线，它能覆盖大量自动化场景。

实际用的时候记住两条原则就行：自动化场景用 `-a never`，不弹审批，让脚本顺畅执行；脚本集成用 `--json`，结构化输出方便程序解析。

下一篇我们聊 [Codex 子智能体与多智能体](./22-Codex%20子智能体与多智能体.md)——让多个 Codex 同时协作完成复杂任务。

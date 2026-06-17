## 从个人工具到团队基础设施
前面几篇讲的 Headless 模式、子智能体、云端任务，都是你一个人在用 Codex。但在团队协作中，有些事情应该**自动化地、标准化地**发生：

- 每个 PR 自动跑一轮代码审查
- 合并前自动做安全扫描
- 提交后自动生成变更日志

**把 Codex 接入 CI/CD 流水线，就是让它从"某个人的本地工具"升级为"团队的自动化基础设施"。**

## 一、核心思路

CI/CD 中使用 Codex 的核心就是 [Headless 模式](./21-Codex%20Headless%20模式.md)中介绍的 `codex exec`。CI 环境没有终端交互，所有操作都通过命令行一次性完成。

基本模式：

```bash
codex exec -a never -s read-only --json "你的任务"
```

三个关键参数：

- **`-a never`**：无需审批，自动放行所有操作。CI 环境没人点"允许"。
- **`-s read-only`**：只读沙箱，Codex 只能读代码不能改。审查类任务推荐用这个。
- **`--json`**：输出 JSON，方便脚本解析结果。

如果需要 Codex 在 CI 中修改代码（比如自动修复 lint 错误），把沙箱调整为 `-s workspace-write`。

## 二、官方 GitHub Action

OpenAI 提供了官方的 GitHub Action：**`openai/codex-action@v1`**。它封装了 CLI 安装、认证、权限配置等环节，几行 YAML 就能跑起来。

### 自动审查每个 PR

```yaml
name: Codex PR Review
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  codex:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run Codex Review
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt: |
            审查这个 PR 的代码变更，重点关注：
            1. 逻辑正确性和潜在 bug
            2. 安全漏洞
            3. 性能问题
            按严重程度排序输出。
          sandbox: read-only
```

每次 PR 创建或更新代码时，Codex 自动审查改动并把结果输出到 CI 日志。

### Action 的核心参数

| 参数 | 作用 | 示例 |
| :--- | :--- | :--- |
| `openai-api-key` | API Key（从 Secrets 传入） | `${{ secrets.OPENAI_API_KEY }}` |
| `prompt` | 任务描述 | 直接写在 YAML 里 |
| `prompt-file` | 从文件读取任务描述（跟 `prompt` 二选一） | `.github/codex/prompts/review.md` |
| `sandbox` | 沙箱模式 | `read-only` / `workspace-write` |
| `model` | 指定模型 | `o4-mini` |
| `effort` | 推理强度 | `low` / `medium` / `high` |
| `output-file` | 把最终结果写入文件 | `codex-output.md` |
| `codex-args` | 传给 CLI 的额外参数 | `["--json"]` |
| `safety-strategy` | 安全策略 | `drop-sudo`（默认） |

Action 的输出 `final-message` 包含 Codex 的最终回复，可以在后续步骤中引用。

### 安全扫描

```yaml
name: Security Scan
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  security:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4

      - name: Security Scan
        id: scan
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt: |
            对这个项目做安全扫描，检查：
            SQL 注入、XSS、CSRF、硬编码密钥、不安全的依赖。
            如果发现高危问题，在输出的第一行写 FAIL。
          sandbox: read-only
          output-file: scan-result.txt

      - name: Check Result
        run: |
          if head -1 scan-result.txt | grep -q "FAIL"; then
            echo "::error::安全扫描发现高危问题"
            cat scan-result.txt
            exit 1
          fi
```

发现高危问题时流水线直接失败，阻止合并。

## 三、手动集成：直接用 codex exec

如果你不想用官方 Action，或者需要更灵活的控制，可以直接在 CI 脚本中调用 `codex exec`：

```yaml
name: Codex Custom
on:
  push:
    branches: [main]

jobs:
  changelog:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2

      - name: Install Codex
        run: curl -fsSL https://codex.openai.com/install.sh | bash

      - name: Generate Changelog Entry
        env:
          CODEX_API_KEY: ${{ secrets.CODEX_API_KEY }}
        run: |
          git diff HEAD~1 | codex exec -a never -s read-only \
            --ignore-user-config --ephemeral \
            "根据这些改动生成一条简洁的变更日志，
            格式：[类型] 描述（类型为 feat/fix/refactor/docs）" \
            >> CHANGELOG.md
```

两个 CI 专用参数值得注意：

- **`--ignore-user-config`**：跳过用户级配置，确保 CI 环境的行为一致
- **`--ephemeral`**：不持久化会话文件，保持 CI 环境干净

## 三、认证配置

CI 环境下的认证是第一个要解决的问题。

### API Key（最常用）

把 Codex 的 API Key 存在 CI 平台的 Secrets 里：

- **GitHub**：Settings → Secrets and variables → Actions → 添加 `CODEX_API_KEY`
- **GitLab**：Settings → CI/CD → Variables → 添加 `CODEX_API_KEY`（勾选 Masked）

```yaml
# GitHub Actions 中引用
env:
  CODEX_API_KEY: ${{ secrets.CODEX_API_KEY }}
```

### 安全底线

无论用哪种认证方式，这几条必须遵守：

| 规则 | 说明 |
| :--- | :--- |
| **绝不硬编码 Key** | 用 CI 平台的 Secrets 机制，不要写在 YAML 里 |
| **定期轮换** | 建议每 90 天换一次 API Key |
| **环境隔离** | dev / staging / prod 用不同的 Key |
| **最小权限** | CI 中的 Key 只给必要的权限 |
| **审计日志** | 定期检查 Key 的使用记录 |

## 四、权限与安全

CI 环境没有人点"允许"，权限配置必须提前想好。

### 推荐配置

| 场景 | 审批策略 | 沙箱 | 说明 |
| :--- | :--- | :--- | :--- |
| 只读审查 | `-a never` | `-s read-only` | 最安全，只分析不修改 |
| 审查 + 自动修复 | `-a never` | `-s workspace-write` | 可以改代码，但限制在工作区内 |
| 完全自动化 | `-a never` | `-s workspace-write` | 配合 `--json` 使用 |

**我的建议：CI 中默认用只读沙箱。** 只有在你明确需要 Codex 修改文件时（比如自动格式化、自动修复 lint 错误），才开放写权限。

### AGENTS.md 在 CI 中的作用

如果你的项目有 AGENTS.md，Codex 在 CI 中执行时也会读取它。你可以在 AGENTS.md 里加一段专门给 CI 场景的指令：

```markdown
## CI/CD 审查规则
当在 CI 环境中运行时：
- 只报告中高严重度的问题，忽略风格偏好
- 输出结果必须包含文件名和行号
- 如果没有发现问题，明确输出 "PASS"
```

## 五、成本控制

CI 中的 Codex 调用很容易失控——每次 push 都触发、每个 PR 都扫描——费用会快速累积。

### 四个控制手段

**1. 控制触发频率**

不是每次 push 都需要完整审查。可以只在 PR 创建时做一次完整扫描，后续 push 做增量检查：

```yaml
on:
  pull_request:
    types: [opened]  # 只在 PR 创建时触发，不在每次 push 时触发
```

**2. 限制扫描范围**

只审查改动的文件，不扫描整个项目：

```bash
# 只审查 PR 中改动的文件
CHANGED=$(git diff --name-only origin/main...HEAD)
echo "$CHANGED" | codex exec -a never -s read-only \
  "审查这些文件的代码质量：$CHANGED"
```

**3. 选择合适的模型**

日常审查不需要最强的模型：

```bash
# 日常审查用较轻的模型
codex exec -m o4-mini -a never "快速审查代码"

# 重要的安全扫描用强模型
codex exec -m o3 -a never "深度安全审查"
```

**4. 设置费用上限**

通过 OpenAI 平台设置 API Key 的月度消费上限，防止意外的费用暴涨。

## 六、实战：完整的 PR 工作流

把上面的能力串起来，一个完整的 PR 自动化工作流是这样的：

```yaml
name: PR Automation
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  # 第一步：代码审查
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Install Codex
        run: curl -fsSL https://codex.openai.com/install.sh | bash
      - name: Code Review
        env:
          CODEX_API_KEY: ${{ secrets.CODEX_API_KEY }}
        run: |
          git diff origin/main...HEAD | codex exec -a never -s read-only \
            "审查代码改动，分三个维度报告：
            1. 正确性问题（bug、逻辑错误）
            2. 安全问题（注入、泄露）
            3. 性能问题（N+1、内存泄漏）"

  # 第二步：安全扫描
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Codex
        run: curl -fsSL https://codex.openai.com/install.sh | bash
      - name: Security Check
        env:
          CODEX_API_KEY: ${{ secrets.CODEX_API_KEY }}
        run: |
          RESULT=$(codex exec -a never -s read-only --json \
            "检查是否有硬编码的密钥、不安全的依赖、SQL 注入风险。
            如果发现高危问题输出 FAIL。")
          if echo "$RESULT" | grep -q "FAIL"; then
            echo "::error::安全扫描未通过"
            exit 1
          fi
```

代码审查和安全扫描并行运行，两个 Job 同时开始。审查结果输出到 CI 日志；安全扫描发现高危问题则直接阻止合并。

## 七、跟 Claude Code 的对比

| 对比维度 | Codex | Claude Code |
| :--- | :--- | :--- |
| CI 启动方式 | `codex exec` | `claude -p` |
| 官方 GitHub Action | 无专用 Action，用 `codex exec` | `anthropics/claude-code-action` |
| 一键安装 | 无 | `/install-github-app` |
| PR 评论集成 | 需要自己写脚本 | `claude-code-action` 原生支持 |
| 权限控制 | 审批策略 + 沙箱 | 权限模式 + 工具白名单 |
| GitLab 支持 | 通过 `codex exec` | 通过 `claude -p` |

Claude Code 在 CI/CD 集成上有一个明显优势：**官方的 `claude-code-action`**。这个 GitHub Action 封装了认证、权限、PR 评论等能力，几行 YAML 就能跑起来。Codex 目前没有类似的官方封装，需要你自己用 `codex exec` 组装流程。

但 Codex 的 `codex exec` 加上 `--json` 输出，灵活性反而更高——你可以完全按自己的需求定制 CI 逻辑。如果你本来就习惯写 CI 脚本，这不是缺点。

## 结语

把 Codex 接入 CI/CD 的核心就一句话：**`codex exec` + `-a never` + `--json`**。

这三个参数让 Codex 能在无人值守的 CI 环境中运行。在这个基础上，你可以组合出代码审查、安全扫描、变更日志等各种自动化流程。

落地时记住两条原则：CI 中默认用只读沙箱，宁可多一步手动操作，也不要在 CI 中给 Codex 过大的写权限；同时控制好触发频率和费用，不是每次 push 都需要完整审查。

下一篇是本系列的最后一篇——「Codex 常见问题排查」，帮你在遇到问题时快速找到解决方案。

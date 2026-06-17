## 一道菜、一台设备、一条供应链——然后呢？
前面几篇文章，我们分别学了 Codex 的几样"武器"：

- [Skills](./11-Codex%20Skills%20技能.md)——写好的做事配方，告诉 Codex 遇到特定场景该怎么干。
- [Hooks](./10-Codex%20Hooks%20钩子.md)——自动触发的流水线脚本，帮你在关键节点做检查、格式化、通知。
- [MCP Server](./12-Codex%20MCP%20扩展.md)——外接的数据源和工具能力，让 Codex 能查数据库、调 API、读文档。

它们各自都好用，但有一个共同的尴尬：**全是散装的**。

想象这样一个场景：你花了两天时间给团队配了一套"后端微服务开发套装"——两个 Skill 负责生成模板代码和写测试，一个 Hook 在每次提交前跑 lint，一个 MCP Server 连着内部的 API 网关。一切都调通了，丝滑无比。然后新同事问你："这套东西怎么装？"你只能甩给他一份五页的安装文档，让他一个个手动配。

**Plugin（插件）** 就是解决这个痛点的。如果 Skill 是一道菜的配方，Hook 是厨房的自动化设备，MCP 是食材供应链，那 Plugin 就是把这些全部打包在一起的**厨房套装**——拆箱即用，不用自己一件件凑。

## 插件的目录结构

一个 Codex 插件本质上就是一个按约定组织的文件夹。我们直接看结构，然后逐层拆解：

```
my-plugin/
├── .codex-plugin/
│   └── plugin.json          # 必需：插件的"身份证"
├── skills/                  # 可选：技能目录
│   └── skill-name/
│       └── SKILL.md
├── hooks/
│   └── hooks.json           # 可选：钩子配置
├── .app.json                # 可选：App 连接器
├── .mcp.json                # 可选：MCP 服务器配置
└── assets/
    ├── icon.png             # 可选：插件图标
    ├── logo.png
    └── screenshots/
```

如果你学过前面几篇，会发现这个结构很眼熟——`skills/` 目录和 [Skills 技能](./11-Codex%20Skills%20技能.md) 里讲的一模一样，`hooks/hooks.json` 和 [Hooks 钩子](./10-Codex%20Hooks%20钩子.md) 里讲的格式一致，`.mcp.json` 和 [MCP 扩展](./12-Codex%20MCP%20扩展.md) 里的配置也是同一套。插件没有发明新概念，它只是给这些零件提供了一个**统一的打包格式**。

唯一的新东西是 `.codex-plugin/plugin.json`——这是插件的清单文件，相当于 npm 包的 `package.json`。

<!-- 此处配图：插件目录结构示意图 -->

### 与 Claude Code 插件的对比

如果你之前用过 Claude Code 的插件系统，会注意到几个差异：

| 对比项 | Codex 插件 | Claude Code 插件 |
| :--- | :--- | :--- |
| 清单目录 | `.codex-plugin/` | `.claude-plugin/` |
| 清单文件 | `plugin.json`（字段更丰富） | `plugin.json`（字段较精简） |
| 独有能力 | App 连接器（`.app.json`）、品牌配置 | 子代理（`agents/`） |
| 市场管理 | `codex plugin marketplace` 命令 | `/plugin` 斜杠命令 |

核心理念是一样的，但 Codex 在清单文件里多了 `interface` 字段用于市场展示，以及 `apps` 字段用于 App 连接器——这些我们接下来会讲。

## plugin.json 详解

`plugin.json` 是插件唯一必需的文件。一个完整的清单长这样：

```json
{
  "name": "backend-toolkit",
  "version": "1.0.0",
  "description": "后端微服务开发套装：模板生成、测试编写、lint 检查、API 网关对接",
  "author": {
    "name": "千古壹号",
    "email": "qianguyihao@gmail.com",
    "url": "https://github.com/qianguyihao"
  },
  "skills": "./skills/",
  "mcpServers": "./.mcp.json",
  "apps": "./.app.json",
  "hooks": "./hooks/hooks.json",
  "interface": {
    "displayName": "Backend Toolkit",
    "shortDescription": "微服务项目的一站式 Codex 工具箱",
    "category": "Productivity",
    "capabilities": ["Read", "Write"],
    "brandColor": "#10A37F",
    "composerIcon": "./assets/icon.png"
  }
}
```

字段分两层来理解：

**基础信息层**——告诉 Codex "这个插件是谁"：

| 字段 | 必填 | 说明 |
| :--- | :--- | :--- |
| `name` | 是 | 插件唯一标识，也是命名空间前缀 |
| `version` | 建议填 | 语义化版本号，不填则无法触发升级提示 |
| `description` | 建议填 | 一句话说明插件用途 |
| `author` | 否 | 作者信息（`name`、`email`、`url` 均可选） |

**能力声明层**——告诉 Codex "这个插件装了哪些零件"：

| 字段 | 说明 |
| :--- | :--- |
| `skills` | 指向技能目录的相对路径 |
| `mcpServers` | 指向 MCP 配置文件的相对路径 |
| `hooks` | 指向钩子配置文件的相对路径 |
| `apps` | 指向 App 连接器配置文件的相对路径 |

**市场展示层**（`interface` 字段）——告诉插件市场"怎么展示这个插件"：

| 子字段 | 说明 |
| :--- | :--- |
| `displayName` | 在市场里显示的名称（可以带空格和中文） |
| `shortDescription` | 市场列表里的简介 |
| `category` | 分类，如 `Productivity`、`DevOps`、`Testing` |
| `capabilities` | 声明需要的权限，如 `["Read", "Write"]` |
| `brandColor` | 品牌色，十六进制值 |
| `composerIcon` | 图标路径 |

> 如果你只是在团队内部用，`interface` 整个字段都可以不写。它主要是给公开发布到市场用的。自己人用嘛，好使就行，不需要包装。

## Marketplace（插件市场）

有了统一的插件格式，下一步自然就是：**去哪找别人的插件？怎么把自己的插件分享出去？**

这就是 **Marketplace（插件市场）** 的角色。Codex 的插件市场于 2026 年 3 月 26 日上线，目前已有 12+ 官方插件和 40+ 社区插件，生态还在快速增长中。

### Marketplace 的层级

Codex 支持多层级的插件市场源，通过 `marketplace.json` 文件配置：

| 层级 | 配置文件位置 | 适用场景 |
| :--- | :--- | :--- |
| 仓库级 | `$REPO_ROOT/.agents/plugins/marketplace.json` | 团队项目共享，跟着代码仓库走 |
| 个人级 | `~/.agents/plugins/marketplace.json` | 个人常用插件，跨项目生效 |

**我的建议是**：团队统一使用的插件放仓库级，个人偏好的工具插件放个人级。这样既保证团队一致性，又不妨碍个人自由度。

`marketplace.json` 支持三种源类型：

```json
{
  "sources": [
    {
      "type": "local",
      "path": "./plugins/my-local-plugin"
    },
    {
      "type": "git-subdir",
      "url": "https://github.com/org/plugins-repo",
      "path": "packages/my-plugin",
      "ref": "main"
    },
    {
      "type": "url",
      "url": "https://github.com/someone/awesome-plugin"
    }
  ]
}
```

- **`local`**：本地路径，适合开发调试阶段。
- **`git-subdir`**：Git 仓库的某个子目录，适合一个仓库里放多个插件的"插件集合"。
- **`url`**：直接指向一个 Git 仓库根目录，最简单的公开分享方式。

### 用命令管理插件

日常操作主要用 `codex plugin marketplace` 这组命令：

```bash
# 从 GitHub 仓库安装插件
codex plugin marketplace add owner/repo

# 指定分支
codex plugin marketplace add owner/repo --ref main

# 只取仓库中某个子目录的插件（适合 monorepo）
codex plugin marketplace add owner/repo --sparse packages/my-plugin

# 从本地目录安装（开发调试用）
codex plugin marketplace add ./my-local-plugin

# 列出已安装的插件
codex plugin marketplace list

# 升级某个插件（不指定名字则升级全部）
codex plugin marketplace upgrade my-plugin

# 删除插件
codex plugin marketplace remove my-plugin
```

安装后，插件会被缓存到 `~/.codex/plugins/cache/$MARKETPLACE/$PLUGIN/$VERSION/` 目录下。

### 会话内的快捷管理

除了命令行，在 Codex 会话中还可以用斜杠命令快速管理：

- **`/plugins`**：打开插件浏览面板，显示已安装和可发现的插件。
- **空格键**：在面板中按空格，切换某个插件的启用/禁用状态。

这种交互方式比敲长命令方便不少，尤其是你想临时关掉某个插件试试效果的时候。

## 手把手：做一个自己的插件

光会装别人的不够，我们来做一个完整的插件练练手。假设你要做一个"代码审查助手"插件，包含：

- 一个 Skill：教 Codex 怎么做代码审查
- 一个 Hook：在每次对话结束时自动生成审查摘要

### 第一步：创建目录结构

```bash
mkdir -p code-reviewer/.codex-plugin
mkdir -p code-reviewer/skills/review
mkdir -p code-reviewer/hooks
```

### 第二步：编写 plugin.json

```json
{
  "name": "code-reviewer",
  "version": "1.0.0",
  "description": "代码审查助手：自动化审查流程 + 审查摘要生成",
  "author": {
    "name": "你的名字"
  },
  "skills": "./skills/",
  "hooks": "./hooks/hooks.json",
  "interface": {
    "displayName": "Code Reviewer",
    "shortDescription": "让 Codex 帮你做专业的代码审查",
    "category": "Code Quality",
    "capabilities": ["Read"]
  }
}
```

把这个文件保存到 `code-reviewer/.codex-plugin/plugin.json`。

### 第三步：编写 Skill

在 `code-reviewer/skills/review/SKILL.md` 中写入审查流程：

```markdown
# Code Review Skill

你是一个严格但友善的代码审查员。审查时遵循以下流程：

1. 先看整体架构是否合理
2. 检查错误处理是否完善
3. 检查命名是否清晰、一致
4. 检查是否有安全隐患（SQL注入、XSS等）
5. 检查性能瓶颈
6. 给出改进建议，按优先级排序（P0/P1/P2）

输出格式：
- 用表格列出每个发现，包含：文件、行号、严重程度、问题描述、修改建议
- 最后给出总体评价（通过/需修改/打回）
```

### 第四步：编写 Hook

在 `code-reviewer/hooks/hooks.json` 中配置：

```json
{
  "hooks": [
    {
      "event": "on_session_end",
      "command": "echo '=== 代码审查摘要已生成 ==='"
    }
  ]
}
```

### 第五步：本地测试

```bash
# 用 --sparse 参数指向本地插件目录进行测试
codex plugin marketplace add ./code-reviewer
```

安装成功后，用 `codex plugin marketplace list` 确认插件已出现在列表中。然后启动 Codex，在 `/plugins` 面板中启用它，试着让 Codex 审查一段代码，看 Skill 是否生效。

### 第六步：发布分享

把 `code-reviewer` 目录推到一个 GitHub 仓库，别人就能通过下面的命令安装了：

```bash
codex plugin marketplace add your-github-name/code-reviewer
```

> 还有一条捷径：Codex 内置了 **`$plugin-creator`** 技能，你可以直接在会话中说"帮我创建一个代码审查插件"，它会帮你把目录结构和配置文件都生成好。跟手动创建比，省去了查文档的时间，你只需要审查生成结果即可。

## 安装策略：控制插件的安装行为

如果你是团队的基础设施负责人，可能会关心：能不能让某些插件默认就装好，或者禁止某些插件被安装？

Codex 提供了 `policy` 配置来控制这些行为：

```json
{
  "policy": {
    "installation": "INSTALLED_BY_DEFAULT",
    "authentication": "ON_INSTALL"
  }
}
```

**`installation` 字段**有三个值：

| 值 | 含义 |
| :--- | :--- |
| `AVAILABLE` | 用户可以自行选择安装（默认值） |
| `INSTALLED_BY_DEFAULT` | 新用户自动安装，但可以卸载 |
| `NOT_AVAILABLE` | 不允许安装（用于屏蔽某些插件） |

**`authentication` 字段**有两个值：

| 值 | 含义 |
| :--- | :--- |
| `ON_INSTALL` | 安装时就要求认证 |
| `ON_FIRST_USE` | 首次使用时才要求认证 |

**推荐做法**：团队必备的插件设为 `INSTALLED_BY_DEFAULT`，确保新同事开箱即用；涉及敏感操作的插件把认证设为 `ON_INSTALL`，安装时就确认权限，比"用的时候再说"更安全。

## 企业管控

在企业环境中，管理员可以通过 `requirements.toml` 中的配置来控制插件分享：

```toml
plugin_sharing = false  # 禁止用户分享和安装非批准的插件
```

这个开关关掉后，只有管理员在 marketplace 源中配置的插件才能被安装。适合对安全合规要求严格的团队。

## 值得关注的插件推荐

目前 Codex 插件市场还在早期阶段（自助发布功能即将推出），但已经有一些好用的插件值得尝试。以下是我的推荐：

| 插件类型 | 用途 | 推荐理由 |
| :--- | :--- | :--- |
| 代码质量类 | lint 规则集成、测试覆盖率检查 | 把团队的代码规范固化成插件，新人无需手动配置 |
| 文档生成类 | API 文档自动生成、CHANGELOG 维护 | 省去重复劳动，保持文档与代码同步 |
| DevOps 类 | CI/CD 配置生成、部署检查 | 把运维经验打包，降低部署出错概率 |
| 项目模板类 | 微服务脚手架、前端项目初始化 | 统一团队项目结构，避免每个人搭出不同的架子 |

**如果你只装一类，装代码质量类的**——它的收益最直接，每次提交都在发挥作用。

## 结语

回顾一下本文的核心内容：

| 你想知道的 | 答案 |
| :--- | :--- |
| 插件是什么 | Skill + Hook + MCP + App 连接器的打包分发单元 |
| 插件长什么样 | `.codex-plugin/plugin.json` + 各零件目录 |
| 怎么安装别人的插件 | `codex plugin marketplace add owner/repo` |
| 怎么管理已装插件 | `codex plugin marketplace list / upgrade / remove` |
| 怎么做自己的插件 | 建目录结构 → 写 `plugin.json` → 放入零件 → 本地测试 → 推到 GitHub |
| 企业怎么管控 | `requirements.toml` 中设置 `plugin_sharing = false` |

Codex 的插件系统和 Claude Code 的思路是一致的：**插件本身不是新能力，而是已有能力的"集装箱"**。它解决的不是"能不能做到"的问题，而是"怎么高效分享和复用"的问题。

到这里，Codex 的核心能力扩展机制——从 [Hooks](./10-Codex%20Hooks%20钩子.md) 到 [Skills](./11-Codex%20Skills%20技能.md)，从 [MCP](./12-Codex%20MCP%20扩展.md) 到 Plugins——我们就全部串起来了。它们之间的关系可以这样理解：Hook 管"什么时候自动做"，Skill 管"怎么做得好"，MCP 管"能调什么外部资源"，Plugin 管"怎么把这些打包带走"。

下一篇[Codex 配置详解](./14-Codex%20配置详解.md)，我们把这些零件背后共用的那份 `config.toml` 彻底讲清楚。

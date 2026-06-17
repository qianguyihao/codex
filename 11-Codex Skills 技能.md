## 如果 Codex 能学会你的工作流
你有没有遇到过这种场景：每次让 Codex 帮你提交代码，你都要把 commit message 的格式、分组策略、changelog 更新规则从头说一遍；每次让它生成组件，你都要把项目的组件规范重新描述一次。

写进 [AGENTS.md](./07-Codex%20记忆与%20AGENTS.md) 吧——那是常驻上下文，启动就加载，而这些流程你未必每次都需要。写成 [Hooks](./10-Codex%20Hooks%20钩子.md) 吧——Hooks 干的是脚本级的机械活，没法承载一套需要 AI 理解、判断、灵活执行的完整工作流。

你需要的是一种东西：**把一套做事的方法打包成"配方"，平时不占上下文，需要的时候 Codex 自动取用。**

这就是 **Skills（技能）**。

如果说 AGENTS.md 是你贴在墙上的团队规范，那 Skill 就像一本本专业配方——厨师（Codex）平时只看书脊上的名字，接到订单后才翻开对应的那本，照着步骤做菜。配方再多，不翻开就不占工作台。

## 一、SKILL.md——技能的核心

每个 Skill 的灵魂是一个叫 **`SKILL.md`** 的 Markdown 文件，它由两部分组成：

1. **Frontmatter（元数据区）**：用 `---` 包裹，写技能的名字和一句话描述。
2. **正文**：Markdown 格式的工作流指令，告诉 Codex 这件事该怎么一步步做。

来看一个实际的例子——一个自动分组提交代码的技能：

```markdown
---
name: commit
description: "按语义分组暂存并提交改动，每组写一条清晰的 commit message"
---

# 语义化提交流程

请按以下步骤处理当前的代码改动：

1. 运行 `git diff` 查看所有改动。
2. 把改动按语义分组——同一功能、同一 bug 修复的文件归为一组。
3. 对每组改动：
   - 用 `git add` 暂存该组文件
   - 写一条符合 Conventional Commits 格式的 commit message
   - 执行 `git commit`
4. 最后运行 `git log --oneline -10`，确认提交结果。
```

这里有个关键细节：**`description` 字段决定了 Codex 会不会自动调用这个技能**。Codex 在启动时只读取每个技能的 `name` 和 `description`，当你的提示词和某个技能的 `description` 语义匹配时，Codex 会自动把它加载进来。所以 description 不能只写"提交代码"这种含糊的词，要把**做什么、什么场景用**都写清楚。

## 二、目录结构：从简单到完整

最简单的技能就是一个文件夹加一个 `SKILL.md`：

```
commit/
└── SKILL.md          # 唯一必需的文件
```

当技能变复杂——比如需要辅助脚本、参考文档、图标资源——可以扩展成这样：

```
commit/
├── SKILL.md              # 技能定义和指令（必需）
├── scripts/              # 可执行脚本（可选）
│   └── validate-msg.sh   # 比如校验 commit message 格式的脚本
├── references/           # 长文档参考（可选）
│   └── commit-spec.md    # 比如完整的提交规范
├── assets/               # 模板和资源（可选）
│   └── changelog.tmpl    # 比如 changelog 模板
└── agents/
    └── openai.yaml       # UI/策略配置（可选）
```

几个要点：

- **scripts/** 里的脚本可以在 SKILL.md 正文中被引用执行，适合放那些需要精确控制的操作（比如正则校验）。
- **references/** 适合放大段参考资料。别把几百行的 API 文档塞进 SKILL.md 正文——那会在技能被加载后一直占上下文。拆到 references 里，Codex 需要时才会去读。
- **agents/openai.yaml** 是可选的元数据配置，后面会讲到。

## 三、技能放在哪？

Codex 会按固定顺序搜索技能，**先找到的优先**。这个查找链从你当前工作目录一直延伸到系统级别：

| 优先级 | 位置 | 说明 |
| :--- | :--- | :--- |
| 最高 | `.agents/skills/` | 当前工作目录 |
| 高 | `../.agents/skills/` | 父目录 |
| 中 | `$REPO_ROOT/.agents/skills/` | 仓库根目录（可提交 Git，团队共享） |
| 中 | `$HOME/.agents/skills/` | 用户主目录，对你所有项目生效 |
| 低 | `/etc/codex/skills/` | 系统管理员配置，适合企业统一管控 |
| 最低 | `~/.codex/skills/.system/` | 系统内置技能 |

跟 [AGENTS.md 的多级发现机制](./07-Codex%20记忆与%20AGENTS.md)思路类似——近的覆盖远的，私人的覆盖公共的。

**我的建议：** 团队共用的技能放 `$REPO_ROOT/.agents/skills/`，提交到 Git，所有人拉下来就能用；个人习惯的技能放 `$HOME/.agents/skills/`。拿不准就放仓库根目录，让规矩跟着项目走。

### 和 Claude Code 的存放位置对比

如果你之前用过 Claude Code 的 Skills，会发现两者的目录约定完全不同：

| 对比项 | Codex | Claude Code |
| :--- | :--- | :--- |
| 目录名 | `.agents/skills/` | `.claude/skills/` |
| 项目级 | `$REPO_ROOT/.agents/skills/` | 项目根目录 `.claude/skills/` |
| 用户级 | `$HOME/.agents/skills/` | `~/.claude/skills/` |
| 系统级 | `/etc/codex/skills/` | 无 |
| 查找方向 | 从当前目录向上逐级搜索 | 只看固定的两个位置 |

Codex 的查找链更长，尤其是「从当前目录逐级向上」这个设计，在 monorepo（多包仓库）里非常实用——你可以在每个子包目录下放专属技能，互不干扰。

## 四、内置技能：开箱即用的能力

Codex 自带了一批官方技能，不用你做任何配置就能直接用。下面逐个介绍：

### plan——规划技能

当你面对一个复杂任务不知道从哪入手时，`plan` 技能会帮你拆解任务、制定执行计划。你可以这样触发它：

```bash
# 在 Codex 对话中输入
$plan 重构这个项目的认证模块，从 JWT 迁移到 OAuth2
```

它会生成一份分步计划，列出需要改哪些文件、执行顺序是什么、有哪些风险点。你确认后再让 Codex 按计划逐步执行。

### skill-creator——交互式技能创建

这是**我最推荐新手用的技能**。与其自己去记 SKILL.md 的格式和目录结构，不如直接让 Codex 帮你创建：

```bash
# 在 Codex 对话中输入
$skill-creator
```

Codex 会交互式地问你几个问题——技能叫什么名字、做什么事、什么时候触发——然后自动帮你生成整个技能目录和 SKILL.md 文件。你要做的只是**审查它生成的内容**，看看 description 准不准、流程步骤对不对。

### $imagegen——图片生成

这是一个比较特殊的内置技能，可以直接在 Codex 对话中生成图片。关于它的详细用法，可以参考 [Codex 内置能力：Web 搜索与图片生成](./09-Codex%20内置能力：Web%20搜索与图片生成.md)。

### $skill-installer——从仓库下载精选技能

Codex 维护了一个社区精选技能仓库，你可以用 `$skill-installer` 直接浏览和安装别人写好的技能，不用自己从零开始造轮子：

```bash
$skill-installer
```

它会列出可用的精选技能，选择后自动下载到你的项目或用户目录。

### $plugin-creator——插件脚手架

如果你想开发 Codex 插件（比 Skill 更重的扩展方式），这个技能会帮你搭建插件项目的基础结构。关于插件的详细内容，后续会在 [Codex Plugins 插件](./13-Codex%20Plugins%20插件.md) 中展开。

## 五、自定义技能：从零开始的完整示例

理论讲完了，我们来动手做一个。假设你的团队有这样一个需求：每次创建新的 React 组件，都要遵循固定的目录结构和代码风格。

### 第 1 步：创建技能目录

```bash
# 在项目根目录下创建技能
mkdir -p .agents/skills/react-component
```

### 第 2 步：编写 SKILL.md

```bash
# 创建并编辑 SKILL.md
touch .agents/skills/react-component/SKILL.md
```

写入以下内容：

```markdown
---
name: react-component
description: "生成符合团队规范的 React 组件。当用户说'创建组件''新建组件''帮我写一个 xxx 组件'时使用。"
---

# React 组件生成流程

当用户要求创建新组件时，按以下规范操作：

## 目录结构

在 `src/components/` 下创建组件目录，结构如下：


ComponentName/
├── index.tsx          # 组件主文件
├── ComponentName.module.css   # 样式文件（CSS Modules）
├── ComponentName.test.tsx     # 单元测试
└── types.ts           # 类型定义（如果 props 超过 3 个）


## 代码规范

- 使用函数式组件 + TypeScript
- Props 类型定义用 interface，命名为 `ComponentNameProps`
- 导出方式：组件用 named export，index.tsx 里 re-export
- 样式用 CSS Modules，类名用 camelCase
- 测试用 React Testing Library，至少覆盖渲染和基本交互

## 注意事项

- 组件名必须是 PascalCase
- 如果用户没指定放在哪个目录，默认放 `src/components/`
- 生成后运行 `npm run typecheck` 确认类型无误
```

### 第 3 步：验证技能

保存后，直接在 Codex 对话中试一试：

```bash
# 方式一：显式调用
$react-component 创建一个 UserProfile 组件，显示用户头像和昵称

# 方式二：直接描述需求，让 Codex 自动匹配
帮我创建一个 SearchBar 组件，支持输入关键词和清空按钮
```

如果 description 写得好，方式二也能自动触发这个技能。

### 更推荐的方式：让 Codex 帮你创建

说实话，上面手动创建的过程主要是帮你理解 Skill 的结构。实际工作中，**直接让 Codex 帮你生成技能更高效**：

```text
帮我创建一个项目级的 Skill，叫 "react-component"。
它的作用是：当我说"创建一个 xxx 组件"时，
在 src/components/ 下按我们的规范生成组件目录，
用函数式组件 + TypeScript，配套 CSS Modules 样式和测试文件。
```

Codex 会直接生成整个目录和 SKILL.md。你负责审查——这才是 Vibe Coding 的正确姿势。

## 六、调用方式：显式、隐式和禁用

技能有三种触发方式，适用于不同场景：

### 显式调用

在对话中用 `$技能名` 直接点名，或者输入 `/skills` 打开技能浏览选择器：

```bash
# 用 $ 前缀直接调用
$commit

# 打开选择器浏览所有可用技能
/skills
```

### 隐式调用（自动匹配）

这是 Skill 的精髓。你不用记"该用哪个技能"，Codex 会根据你的提示词和技能的 `description` 字段做语义匹配，自动加载最合适的技能。

比如你有一个 description 写着"按语义分组暂存并提交改动"的技能，当你说"帮我把这些改动提交了"时，Codex 就会自动把这个技能加载进来。

### 禁用自动匹配

有些技能有副作用（比如部署到生产环境、删除数据），你不希望 Codex 自作主张地触发它们。这时候可以在 `agents/openai.yaml` 中关掉自动匹配：

```yaml
# agents/openai.yaml
policy:
  allow_implicit_invocation: false  # 关闭自动匹配，只能手动调用
```

加了这个配置后，该技能只能通过 `$技能名` 或 `/skills` 选择器手动触发。**对于部署、发版、数据清理这类操作，强烈建议关掉自动匹配。**

## 七、渐进式加载：为什么技能不怕多

你可能会担心：技能多了，是不是每次启动都要加载一大堆内容，上下文很快就满了？

不会。Codex 的技能系统采用了**渐进式加载（Progressive Disclosure）** 机制，分三个阶段：

| 阶段 | 加载内容 | 上下文占用 |
| :--- | :--- | :--- |
| 启动时 | 只读取所有技能的 `name` + `description` | 约 2%（约 8000 字符） |
| 技能被选中时 | 加载完整的 SKILL.md 正文 | 视正文长度而定 |
| 执行过程中 | 按需加载 scripts/、references/ 中的文件 | 用多少加多少 |

这意味着你可以放心地积累几十个技能，启动时的开销几乎可以忽略——它们只以"书脊"（name + description）的形态存在于上下文中，只有真正被用到的那一本才会被"翻开"。

这个设计跟 Claude Code 的 Skills 基本一致，两者都做了渐进式加载。

## 八、agents/openai.yaml：高级配置

每个技能目录下可以放一个 `agents/openai.yaml`，用来配置 UI 展示、策略控制和工具依赖。这个文件完全可选，大多数技能用不到，但了解一下有助于你做更精细的控制。

```yaml
# agents/openai.yaml 完整示例

interface:
  display_name: "React 组件生成器"      # 技能选择器中显示的名称
  short_description: "一键生成规范组件"   # UI 中的简短描述
  icon_small: "./assets/small-logo.svg"  # 小图标
  icon_large: "./assets/large-logo.png"  # 大图标
  brand_color: "#3B82F6"                 # 品牌色
  default_prompt: "请描述你要创建的组件"   # 默认的引导提示

policy:
  allow_implicit_invocation: false       # 是否允许自动匹配触发

dependencies:
  tools:
    - type: "mcp"                # 依赖的工具类型
      value: "filesystem"        # 工具名称
      transport: "streamable_http"
      url: "https://mcp.example.com/fs"
```

三个区块的作用：

- **interface**：控制技能在 UI 中的展示方式，包括名称、图标、品牌色。如果你要把技能分享给团队或社区，这些能让它看起来更专业。
- **policy**：控制技能的触发策略。目前最常用的就是 `allow_implicit_invocation` 这个开关。
- **dependencies**：声明技能依赖的外部工具（比如 [MCP 服务](./12-Codex%20MCP%20扩展.md)）。Codex 在加载技能时会检查依赖是否可用。

## 九、Codex Skills vs Claude Code Skills

如果你学过 Claude Code 系列的 [Skills 技能](../01-Claude%20Code%20使用指南/11-Claude%20Code%20的%20Skills%20技能.md)，这张对比表帮你快速抓住两者的异同：

| 对比项 | Codex Skills | Claude Code Skills |
| :--- | :--- | :--- |
| 核心文件 | `SKILL.md`（相同） | `SKILL.md`（相同） |
| 元数据格式 | YAML frontmatter（name + description） | YAML frontmatter（description 为主） |
| 存放目录 | `.agents/skills/` | `.claude/skills/` |
| 查找机制 | 从当前目录逐级向上，直到系统级 | 只查项目级和用户级两个位置 |
| 显式调用 | `$技能名` 或 `/skills` 选择器 | `/技能名` |
| 隐式调用 | 支持，基于 description 自动匹配 | 支持，逻辑类似 |
| 禁用自动触发 | `agents/openai.yaml` 中设置 | frontmatter 中 `disable-model-invocation: true` |
| 渐进式加载 | 支持，启动时只加载摘要 | 支持，机制类似 |
| UI 配置 | 通过 `agents/openai.yaml` 定义图标、品牌色等 | 无专门的 UI 配置文件 |
| 系统级管理 | 支持 `/etc/codex/skills/`，适合企业管控 | 不支持 |

核心思路是一样的——把可复用的工作流封装成按需加载的"配方"。差别主要在目录约定和配置细节上。如果你已经在 Claude Code 里写过 Skill，迁移到 Codex 只需要把文件搬到 `.agents/skills/` 目录，然后微调一下 frontmatter 格式即可。

## 十、写好 Skill 的实战经验

写了几十个 Skill 之后，我最大的体会是：**description 是成败的关键**。它决定了 Codex 能不能在对的时候自动调用对的技能，好的 description 要同时包含"做什么"和"什么时候用"。对比一下：

```yaml
# 差的 description——太笼统，Codex 不知道什么时候该用
description: "处理代码提交"

# 好的 description——明确了动作和触发场景
description: "按语义分组暂存并提交改动。当用户说'提交代码''commit 一下'或完成一个功能需要提交时使用。"
```

正文则要短、要聚焦。技能一旦被加载，正文会在整段对话中一直占着上下文，所以大段参考资料应该拆到 `references/` 目录，在正文里用"详见 references/xxx.md"指引即可。同样的道理，**一个技能只做一件事**——别把"代码审查 + 自动修复 + 提交 + 部署"全塞进一个 Skill，拆成多个小技能，Codex 可以按需组合，灵活度更高。

还有一条跟安全有关：部署、发版、删数据这类有副作用的操作，一定要在 `agents/openai.yaml` 中设 `allow_implicit_invocation: false` 关掉自动触发，防止 Codex 自作主张。

最后是起步方式上的一点心得：让 `$skill-creator` 帮你生成初版，再根据实际使用效果手动打磨 description 和正文，这比从空白文件开始写高效得多。

## 结语

Skill 解决的核心问题是：**把你反复做的事情变成 Codex 的肌肉记忆，而且不浪费上下文。**

AGENTS.md 告诉 Codex "你该遵守什么规矩"，Skill 告诉它"这类活该怎么干"。两者配合，Codex 才能从一个通用助手变成真正懂你项目的专属帮手。

建议从团队里最频繁的三个操作流程开始——也许是组件生成、也许是代码提交规范、也许是 PR 审查清单——把它们封装成 Skill，用上一周你就会发现，再也回不去了。

下一篇我们讲 [Codex MCP 扩展](./12-Codex%20MCP%20扩展.md)——看看怎么给 Codex 外接数据库、浏览器、API 这些"新的手"。

## 每次都在重复自我介绍？
换一个项目、开一次新会话，你又得把同样的话说一遍："这个项目用 Go 写的""测试用 pytest""提交信息写英文"……如果你之前用过 Claude Code，一定对这个痛点不陌生——那边的解决方案是 `CLAUDE.md`。

Codex 的思路一样，但**文件名不同、加载机制也不同**。Codex 用的是 **`AGENTS.md`**，而且在「项目指令」之外还提供了一套独立的**记忆系统（Memory）**，可以跨会话自动积累经验。

本文先讲 AGENTS.md（这是你每天都会用到的核心），再讲记忆系统。两者定位不同，别搞混：

| 机制 | 定位 | 谁来写 | 生效方式 |
| :--- | :--- | :--- | :--- |
| **AGENTS.md** | 项目/全局指令 | 你手动维护 | 启动时自动加载 |
| **Memory** | 跨会话经验积累 | Codex 自动提取 | 后台静默注入 |

## 一、AGENTS.md：给 Codex 立规矩

### 1.1 它是什么

**AGENTS.md** 是一份 Markdown 文件，Codex 每次启动时会自动读取它，把内容当作背景知识和行为指令。你在里面写什么，Codex 就照着办。

如果你学过 Claude Code 系列，可以直接这样理解：**AGENTS.md 之于 Codex，就像 CLAUDE.md 之于 Claude Code**。概念完全对等，只是文件名不同。

一份典型的 AGENTS.md 长这样：

```markdown
# 项目指令

这是一个 Python 3.12 + FastAPI 的后端服务。

## 开发规范
- 包管理用 uv，不要用 pip
- 类型标注必须写完整，不要用 Any
- 所有 API 返回统一用 Response 模型包装
- 提交信息用英文，格式：<type>(<scope>): <description>

## 常用命令
- 启动服务：uv run uvicorn main:app --reload
- 跑测试：uv run pytest -x
- 类型检查：uv run mypy .
```

### 1.2 放在哪？——多级发现机制

这是 AGENTS.md 跟 Claude Code 的 CLAUDE.md **最大的区别**：Codex 的发现顺序更复杂，而且引入了一个「覆盖」（override）机制。

Codex 启动时，会按以下顺序依次查找文件，**所有找到的文件内容会拼接在一起**，越靠前的优先级越高：

| 优先级 | 位置 | 说明 |
| :--- | :--- | :--- |
| 最高 | `~/.codex/AGENTS.override.md` | 全局覆盖，你的个人「最高指令」 |
| 高 | `~/.codex/AGENTS.md` | 全局指令，对所有项目生效 |
| 中 | 从 Git 根目录到当前工作目录，逐级查找 | 每个目录先查 `AGENTS.override.md`，再查 `AGENTS.md`，每个目录最多取一个文件 |

用一个实际例子来说明。假设你的项目结构是这样的：

```
~/.codex/
├── AGENTS.md                    ← 全局指令
└── AGENTS.override.md           ← 全局覆盖（最高优先级）

~/projects/my-app/               ← Git 根目录
├── AGENTS.md                    ← 项目根目录指令
├── packages/
│   └── api/
│       ├── AGENTS.md            ← 子目录指令
│       └── ...
└── ...
```

当你在 `~/projects/my-app/packages/api/` 目录下启动 Codex 时，它会依次读取：

1. `~/.codex/AGENTS.override.md`（全局覆盖）
2. `~/.codex/AGENTS.md`（全局指令）
3. `~/projects/my-app/AGENTS.md`（Git 根目录）
4. `~/projects/my-app/packages/AGENTS.md`（如果存在的话）
5. `~/projects/my-app/packages/api/AGENTS.md`（当前工作目录）

所有内容拼接后一并注入上下文，**近目录的内容优先级更高**。

<!-- 此处配图：多级 AGENTS.md 发现流程示意图 -->

#### override 文件有什么用？

你可能会问：既然内容会拼接，为什么还需要 `AGENTS.override.md`？

实战中最常见的场景是：**团队项目里已经有了一份 AGENTS.md，但你个人有些特殊习惯想加进去，又不想改团队的文件**。这时候在 `~/.codex/AGENTS.override.md` 里写你的个人偏好，它的优先级最高，能"盖过"项目里的设定。

比如团队的 AGENTS.md 写了"提交信息用英文"，但你在全局覆盖里写"回复我时用中文"，两者互不干扰——前者约束代码行为，后者约束对话语言。

### 1.3 跟 Claude Code 的对比

如果你已经熟悉 Claude Code 的 CLAUDE.md，这张表能帮你快速理清两边的差异：

| 对比项 | Codex (AGENTS.md) | Claude Code (CLAUDE.md) |
| :--- | :--- | :--- |
| 文件名 | `AGENTS.md` / `AGENTS.override.md` | `CLAUDE.md` |
| 全局位置 | `~/.codex/` | `~/.claude/` |
| 覆盖机制 | 有 `override` 文件，优先级最高 | 无 override 概念 |
| 子目录支持 | 从 Git 根到工作目录逐级查找 | 类似，按需加载子目录 |
| 文件导入 | 不支持 `@` 导入语法 | 支持 `@` 导入其他文件 |
| 备选文件名 | 可配置（见下文） | 无 |
| 大小限制 | 默认 32 KiB，可配置 | 无硬性限制 |
| 快速生成 | `/init` 命令 | `/init` 命令 |

一个值得注意的差异：Claude Code 支持在 CLAUDE.md 里用 `@docs/xxx.md` 的语法把其他文件拉进来，**Codex 目前不支持这个**。如果你的指令内容很多，就得靠多级目录的 AGENTS.md 来拆分，而不是在一个文件里 import。

### 1.4 怎么写好 AGENTS.md

写 AGENTS.md 的原则跟写 CLAUDE.md 一样——**写具体的指令，不写空泛的愿望**。

推荐这样组织内容：

```markdown
# 项目概述
一两句话说清楚这是什么项目、用什么技术栈。

## 开发规范
- 用列表列出每条规矩，一条一行
- 写明确的指令，比如「用 pnpm」而不是「注意包管理」

## 常用命令
把 build、test、lint 等命令列出来，Codex 需要跑命令时就不用猜了。

## 项目结构（可选）
如果目录结构不一目了然，简要说明关键目录的作用。

## 注意事项（可选）
写一些容易踩坑的点，比如「不要删 migrations 目录」「环境变量在 .env.local 里」。
```

几条实用建议：

- **控制篇幅**。默认大小限制是 32 KiB，写太长反而稀释重点。把真正需要长期遵守的规矩写进去，临时的需求直接在对话里说。
- **用列表，别写大段文字**。Codex 解析列表比解析长段落更准确。
- **定期清理**。技术栈升级了、规范变了，记得回去更新，别让过时的指令误导 Codex。

### 1.5 快速生成：/init 命令

新项目第一次用 Codex，不知道 AGENTS.md 该写什么？直接在 Codex 里运行：

```bash
/init
```

Codex 会扫描你的项目结构、读取 README 和配置文件，然后**自动生成一份 AGENTS.md 草稿**。你在它的基础上增删修改就行，比从零开始写省事得多。

这跟 Claude Code 的 `/init` 命令功能完全一样，连交互方式都差不多。

### 1.6 验证是否加载成功

写完 AGENTS.md 后，怎么确认 Codex 确实读到了？跑一行命令：

```bash
codex --ask-for-approval never "Summarize the current instructions."
```

> 补充：`--ask-for-approval never`（可简写为 `-a never`）表示不弹出任何审批确认，直接执行。适合这种快速验证的场景。

如果 Codex 能准确复述你写的内容，说明加载成功。如果它一脸茫然，检查一下文件路径和文件名是否正确。

### 1.7 配置项调整

如果默认的文件名和大小限制不满足你的需求，可以在 `config.toml` 中调整：

```toml
# 备选文件名：如果目录下没有 AGENTS.md，就找这些文件
project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]

# 最大字节数：默认 32 KiB，可以调大
project_doc_max_bytes = 65536  # 64 KiB
```

**`project_doc_fallback_filenames`** 这个配置挺实用——如果你的团队已经有了一份 `TEAM_GUIDE.md` 之类的项目说明文件，不用改名，直接配置成备选文件名，Codex 就能识别。

## 二、记忆系统（Memory）：让 Codex 自己学会记笔记

AGENTS.md 是你手动维护的「规矩清单」，而**记忆系统是 Codex 自动从对话中提取经验、下次会话自动注入的能力**。

打个比方：AGENTS.md 像你写给新同事的「项目须知」文档，记忆系统则像这个同事自己的工作笔记本——用得越多，记得越多。

### 2.1 默认是关闭的

跟 Claude Code 不同，**Codex 的记忆系统默认没有开启**，需要你手动打开。

在 `~/.codex/config.toml`（Codex 的配置文件）中添加：

```toml
[features]
memories = true  # 开启记忆系统
```

开启后，Codex 会在对话结束时自动从中提取有价值的信息，存储到 `~/.codex/memories/` 目录下。

### 2.2 记忆怎么工作

开启后，记忆系统的行为是这样的：

1. **对话中**：Codex 正常跟你协作，不会有任何额外干扰。
2. **对话结束或空闲时**：Codex 在后台分析这次对话，提取出有价值的经验（比如你纠正过它的地方、你明确要求的偏好）。
3. **下次对话开始时**：已有的记忆会被自动注入上下文，Codex 就「记住」了之前学到的东西。

几个值得了解的细节：

- **短暂会话会被跳过**：如果你只是问了一句话就结束了，Codex 不会从中提取记忆，避免噪音。
- **自动脱敏**：提取记忆时会自动过滤掉密钥、token 等敏感信息，不用担心秘密泄露。
- **后台更新**：记忆的提取和整合是在线程空闲时后台进行的，不会阻塞你的操作。

### 2.3 会话内控制：/memories 命令

在对话过程中，你可以随时用 `/memories` 命令来控制当前会话的记忆行为：

```bash
/memories
```

这个命令会让你切换两个开关：

- 当前线程是否**使用已有记忆**（把之前积累的经验注入进来）
- 当前线程是否**贡献给未来记忆**（把这次对话中的经验提取出来）

什么场景会用到它？比如你在做一些实验性的探索，不希望这些非常规的操作被记住、影响以后的行为，就可以临时关掉「贡献给未来记忆」。

### 2.4 详细配置项

记忆系统的所有配置都在 `config.toml` 的 `[memories]` 节下面：

```toml
[memories]
# 新线程是否自动生成记忆
generate_memories = true

# 是否将已有记忆注入会话
use_memories = true

# 使用 MCP 或 Web 搜索时，排除记忆生成（避免外部信息污染记忆）
disable_on_external_context = true

# 最低速率限制余量百分比（API 调用紧张时暂停记忆生成）
min_rate_limit_remaining_percent = 20

# 用于提取记忆的模型（覆盖默认模型）
# extract_model = "o3-mini"

# 用于整合记忆的模型（覆盖默认模型）
# consolidation_model = "o3-mini"
```

大多数配置保持默认就行。我建议关注的是 **`disable_on_external_context`**——如果你经常用 MCP 工具或 Web 搜索，建议保持 `true`，防止外部信息被错误地当成「你的偏好」记下来。

### 2.5 地区限制

需要提醒一下：**记忆系统在 EEA（欧洲经济区）、英国和瑞士地区暂不可用**。如果你在这些地区使用 Codex，开启 `memories = true` 后可能不会生效。这应该是数据合规方面的限制。

## 三、AGENTS.md 与记忆系统怎么配合？

两者不是二选一的关系，而是互补的：

| 维度 | AGENTS.md | 记忆系统 |
| :--- | :--- | :--- |
| 内容来源 | 你手动编写 | Codex 从对话中自动提取 |
| 适合存放 | 明确的项目规范、技术栈、常用命令 | 隐性偏好、踩坑经验、纠正记录 |
| 可控性 | 完全可控，想改就改 | 半自动，可通过 `/memories` 调节 |
| 团队共享 | 提交到 Git，团队共享 | 仅个人，存在本机 |
| 使用建议 | **必须配置**，每个项目都该有 | 可选开启，长期使用效果更好 |

我的建议是：**AGENTS.md 是基本功，所有项目都配上；记忆系统是加分项，开了之后越用越顺手**。

## 结语

回到开头的问题：怎么不再重复自我介绍？答案分两半：**确定的规矩**写进 AGENTS.md，一次搞定，永久生效；**个人偏好**则交给记忆系统自动积累，用得越久 Codex 越懂你。

如果你之前用过 Claude Code 的 CLAUDE.md，迁移到 Codex 的 AGENTS.md 几乎零成本——把内容搬过来、文件名改一下就行。唯一要注意的是 Codex 不支持 `@` 导入语法，如果你的 CLAUDE.md 里有 import，需要把被引用文件的内容直接合并进来，或者用多级目录的方式拆分。

关于 Codex 配置文件 `config.toml` 的更多细节，可以参考 [Codex 权限模式与沙箱](./08-Codex%20权限模式与沙箱.md) 一文，那里会更系统地介绍 Codex 的配置体系。

[English](README.md) | **简体中文**

# Agentic Research Wiki

> 为 AI 科研 / 长周期项目构建的 Agent-native 项目 Wiki。
> 
> 一套可 fork 的 Markdown wiki 骨架 + `CLAUDE.md`，**让 Agent 和你一样了解你的项目**。

## ✨ 一句话 Prompt，Agent 就能跑起来

> “把 st3 数据处理成 gop，8 卡并行，创建对应启动脚本、文档和记录。”
> 
> ——项目背景是什么？什么是st3、gop？之前的启动脚本在哪？文档写在哪？
> 
> **不用每次在 Prompt 中繁琐声明，因为 Agent 和你一样了解这个项目！**

<p align="center">
  <img src="attachments/README.png" alt="一句话 Prompt 示例" width="848">
</p>

我们为科研项目构建了一个 wiki 框架，外加一份 `CLAUDE.md` / `AGENTS.md` 告诉 Agent 怎么读它，同时做到人类可读和 Agent 可读。

收到 Prompt 后，Agent 会读取 `CLAUDE.md` ，自己从 `Overview.md` 进入，找到 Data / Training / Eval 的对应 Overview，拼出路径、配置、命名约定，然后写脚本、起任务、把记录**回写**到对应文档。

✨ 任务完成后自动回写：

<p align="center">
  <img src="attachments/README-1.png" alt="任务完成后的回写示例" width="350">
</p>

## 🎯 要解决的痛点

当你用 Claude Code / Codex 这类 Agent 改动代码或起训练时：

1. **想让 Agent 做一件事，先要花几分钟写一段很长的 prompt，把上下文一条条粘给它**——项目在做什么、数据在哪、之前的训练脚本参考哪份、命名规则是什么、配置文件放在哪个目录……真正给它的指令反而不长。写得很累，还容易漏。
2. **数据 / 训练 / 评测常常分布在不同仓库**，checkpoint 又在集群某处，Agent 没有统一入口去找。
3. **同时开多个 Agent 改同一个项目，很容易乱**：人脑在几个任务之间来回切，出错率飙升。
4. **过几周回来，自己都记不清 run-7 和 run-9 差在哪**——更别指望 Agent 能记得。

> 核心症结是同一个：**Agent 没有项目的持久上下文，每次对话都从零开始。**

## 💡 解决方案

为每个科研项目建一个 Obsidian wiki 仓库，再加一份 `CLAUDE.md` / `AGENTS.md` 告诉 Agent 怎么读这个仓库：

- 文档之间用 wiki 风格 `[[ ]]` 链接串联，以 `Overview.md` 作为**唯一入口**。
- 每篇文档篇幅受控，Agent **渐进式披露**地按需往下读，而不是一上来就被整个项目淹没。
- Agent 跑完任务之后，把数据批次、训练记录、评测结果**回写**到对应文档，下一次就不用重新解释。

下图是本仓 Obsidian Graph View 的实际截图（文件名已脱敏）。可以看到以 `Overview` 为中心，通过 `[[ ]]` 链接向 Data / Training / Eval 等各个分区辐射，最终形成一张文档图——Agent 顺着这张图，从唯一入口按需下钻到任何一个子任务。

<p align="center">
  <img src="attachments/README.zh-CN.png" alt="以 Overview 为中心的文档链接图（Obsidian Graph View）" width="600">
</p>

## 📁 仓库结构

这个仓库本身就是一个**可以直接拷贝、按自己项目改写**的抽象骨架：

```
Overview.md               # 唯一入口：项目背景、目标、方法、任务导航
CLAUDE.md / AGENTS.md     # Agent 读写规范（Claude Code / Codex 等）
Storyline/                # 从 Overview 拆出来的长叙事：Introduction / RelatedWork / Target
Data/                     # 数据任务分区（DataOverview + Records/）
Training/                 # 训练任务分区（TrainingOverview + Records/）
Eval/                     # 评测任务分区（EvalOverview + Records/）
ExperimentalTracks/       # 尚未收敛的分支技术路线（含 abandoned/ 归档）
ResearchNotes/            # 背景调研、方案比较、决策依据（仅按需读取）
Shared/                   # 跨任务复用的技术笔记（环境、集群、通用工具等）
skills/                   # 配套 Skill（import-notes、project-doc-update）
zh-CN/                    # 上面这份 wiki 的完整中文镜像
```

这是一个通用框架，可适用于大部分的AI科研项目，也可根据实际项目稍作修改。

## 🌐 中英文版本

- **英文（默认，放在仓库根目录）**：`README.md`、`Overview.md`、`CLAUDE.md`、`AGENTS.md`、`Data/`、`Training/`、`Eval/` …
- **简体中文（完整镜像）**：本文件 `README.zh-CN.md` 放在根目录；完整中文 wiki 镜像放在 [`zh-CN/`](zh-CN/) 下（`zh-CN/Overview.md`、`zh-CN/CLAUDE.md`、`zh-CN/Data/`、`zh-CN/Training/`、`zh-CN/Eval/` …）。

如果你 fork 本仓库后只用一种语言，可以直接删掉另一份。

## 🚀 快速开始

1. fork / clone本仓库
2. 用你顺手的 Markdown 编辑器打开（推荐 Obsidian，见下方「编辑器选择」）
3. 按自己的项目改写 `Overview.md`（或中文版的 `zh-CN/Overview.md`），以及 Data / Training / Eval 下的 Overview
4. 把你的 Agent 指向本仓库的 `CLAUDE.md` / `AGENTS.md`（中文版在 `zh-CN/` 下）
5. 开始用一句话 prompt

### 编辑器选择

**Obsidian 不是硬依赖**。本仓所有文档都是纯 Markdown，`[[ ]]` 只是 wiki 风格的链接写法，多种工具都能解析：

- **Obsidian**（推荐）：原生支持 `[[ ]]`，有反向链接和关系图谱
- **VSCode** + [Foam](https://foambubble.github.io/foam/) 或 [Markdown Links](https://marketplace.visualstudio.com/items?itemName=tchayen.markdown-links) 扩展
- **Logseq / Dendron / SiYuan** 等任何支持 `[[ ]]` 的笔记工具
- **裸文本编辑器**：Agent 本来就按 `[[ ]]` 当普通文本搜索，纯 vim / nano 也能用

## 🛠️ 配套 Skill

本仓在 `skills/` 下提供两个开箱即用的 skill：

### `import-notes`：导入已有笔记

如果有正在进行中的科研项目，你可能在别的笔记软件里已经攒了不少相关笔记。这个 skill 让 Agent 按本仓当前的规则，自动把你已有的笔记分类归位到对应目录，并同步更新索引。

支持两种输入：

- **文件夹**：给出目录路径，Agent 会遍历读取里面所有它能读的格式（`.md` / `.txt` / `.pdf` / `.docx` / 网页剪藏……）
- **内联 prompt**：直接把笔记内容贴进对话里

用法：触发 `/import-notes`（或直接对 Agent 说"导入这些笔记"、"把这批笔记整合进来"），Agent 会先给出迁移计划，你确认后再写入。加上"批量模式"则跳过逐条确认。**可以分多次导入**，有新的批次随时再跑一次即可。

### `project-doc-update`：按规则维护文档

Agent 在新增、修改、整理项目文档时，需要遵守本仓的文档组织规则（去哪个目录、怎么命名、怎么链接、怎么归档）。这个 skill 把这些规则集中在一处，在 Agent 改文档时自动触发，保证 wiki 结构始终一致。

用法：一般不用显式调用。当你让 Agent 动项目文档时（例如"把这次评测结果写进 eval 记录"、"整理一下 ExperimentalTracks 下过时的路线"），Agent 会自动套用它。如果你想让 Agent 强制按规则过一遍，可以说"按 project-doc-update 的规则整理文档"。

### 安装（以 Claude Code 为例）

把本仓 `skills/` 下的所有 skill 一次性并入 Claude Code 的 skills 目录即可。

**用户级**（全局可用）：

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

**项目级**（仅本仓可用）：

```bash
mkdir -p .claude/skills
cp -r skills/* .claude/skills/
```

其它兼容 `SKILL.md` 约定的 Agent 工具（Codex 等）同理，把 `skills/` 下的内容放到它的 skills 搜索路径即可，或在 prompt 中直接引用对应的 `SKILL.md` 文件。

## ❓ FAQ

### 为什么不直接写一份 `CLAUDE.md` / `.cursorrules` ？

单文件规则（`CLAUDE.md` / `AGENTS.md` / `.cursorrules` ）在小项目里够用，但科研项目跑一段时间后会遇到三个问题：

1. **上下文膨胀**：数据、训练、评测、实验路线、调研笔记都塞进一个文件，Agent 上下文放不下。
2. **没有渐进式披露**：Agent 无法按任务类型只读相关那一块。训练任务不需要看数据处理细节，评测任务不需要看已放弃的实验路线。
3. **没有回写闭环**：单文件规则是只读的"指令"，不是一个可以被 Agent 增量维护的"项目记忆"。

本仓的做法是把 `CLAUDE.md` / `AGENTS.md` **当作 Agent 的"导航指令"**（告诉它从哪进、怎么读、怎么写），而把真正的项目上下文拆分到 Obsidian wiki 里，让 Agent **按需读取、持续回写**。

### 目录应该如何放？

推荐的多仓库布局（也是本仓 `Overview.md` 里假设的结构）：

```
{{项目根目录}}/
├── ResearchProjectWiki/         # 文档仓库（本仓 fork），Agent cwd 默认放这里
│   ├── CLAUDE.md / AGENTS.md
│   ├── Overview.md
│   ├── {{数据处理仓库}}         # → 软链到 {{代码根目录}}/{{数据处理仓库}}
│   ├── {{训练仓库}}             # → 软链到 {{代码根目录}}/{{训练仓库}}
│   └── {{评测仓库}}             # → 软链到 {{代码根目录}}/{{评测仓库}}
├── {{代码根目录}}/
│   ├── {{数据处理仓库}}/
│   │   └── datasets/            # → 软链到 {{数据根目录}}/processed/
│   ├── {{训练仓库}}/
│   │   └── outputs/             # → 软链到 {{输出根目录}}/
│   └── {{评测仓库}}/
├── {{数据根目录}}/                  # 原始数据 + 处理产物
└── {{输出根目录}}/                  # checkpoint / 日志 / 评测结果
```

**启动 Agent 时 `cd` 到文档仓库根目录**（`ResearchProjectWiki/`）即可。`CLAUDE.md` 会自动被 Claude Code 加载，Agent 从 `Overview.md` 进入，沿着软链就能访问到所有代码仓库、数据和输出路径。你不需要把 Agent 切到各个代码仓再来回跳。

### Claude Code 之外的 Agent，如何接入？

本仓的 wiki 结构和 skills 都是纯 Markdown，与 Agent 工具解耦。接入方式对照：

| Agent 工具         | 规则文件放哪                                 | Skills / 自定义指令放哪                        |
| ---------------- | -------------------------------------- | --------------------------------------- |
| Claude Code      | 自动读 `CLAUDE.md`（项目根）                   | `~/.claude/skills/` 或 `.claude/skills/` |
| Codex CLI        | 自动读 `AGENTS.md`（项目根）                   | `~/.agents/skills/` 或 `.agents/skills/` |
| Cursor           | `.cursor/rules/*.mdc` 或 `.cursorrules` | 在 rules 中 `@` 引用 SKILL.md               |
| 其它               | 指向 `CLAUDE.md` 或 `AGENTS.md` 作为系统提示    | 把 `skills/` 目录路径告诉 Agent                |

对于没有原生 skill 机制的工具，最省事的做法是：在它的规则文件里加一句 *"涉及文档维护时，请遵循 `skills/project-doc-update/SKILL.md` 的规则"*。

## 📄 License

本仓采用 [MIT License](LICENSE)，可自由 fork、修改、商用。

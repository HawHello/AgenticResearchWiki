# 项目概览

## 项目目标
{{用 3 句话说明：项目要解决什么问题、采用什么思路、期望达到什么效果}}

具体背景和概述：[[Introduction]]
相关工作和区别：[[RelatedWork]]
**目标效果和当前达成情况**：[[Target]]

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

我们要训练一个 7B 规模的通用中文多模态模型，解决现有开源模型在中文 OCR + 图表理解上的明显短板。
整体思路是：在通用 VLM 预训练之上，叠加一份自建的中文文档/图表高质量指令数据做 SFT。
目标是在 CCBench / DocVQA-zh 上达到同规模开源模型的 SOTA。
-->

## 当前主线方法
{{用 3 句话说明当前主线方法的核心做法；分支/实验性路线写到 ExperimentalTracks/}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

以 Qwen2-VL-7B 为 backbone，冻结 vision encoder，只训 projector + LLM。
两阶段训练：先用 120M 图文 caption 做 continue-pretrain，再用 2M 自建中文指令数据做 SFT。
评测以 CCBench / DocVQA-zh / MMBench-cn 三项为主指标。
-->

## 当前默认设定
- {{默认模型 / backbone}}
- {{默认数据集 / 数据规模}}
- {{默认训练配置：卡数、batch size、learning rate 等}}
- {{默认评测集 / 指标}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

- Qwen2-VL-7B-Instruct
- pretrain: 120M 图文对（laion-zh 筛选 + 自采）；sft: 2M 自建指令
- 8×A100 80G，DeepSpeed ZeRO-2，global bs 512，lr 1e-5，cosine decay
- CCBench / DocVQA-zh / MMBench-cn
-->


## 代码、数据和输出路径

- `{{数据处理仓库名}}`：数据处理。见 [[DataOverview]]
  {{绝对路径}}（软链到了当前文档仓库）

- `{{训练仓库名}}`：训练。见 [[TrainingOverview]]
  {{绝对路径}}（软链到了当前文档仓库）

- `{{评测仓库名}}`：评测。见 [[EvalOverview]]
  {{绝对路径}}（软链到了当前文档仓库）

- `文档仓库`：项目文档中心，即本文档所在目录
  {{绝对路径}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

- `data-pipeline`：数据处理。见 [[DataOverview]]
  `/home/alice/code/data-pipeline`（软链到了当前文档仓库）

- `mllm-train`：训练。见 [[TrainingOverview]]
  `/home/alice/code/mllm-train`（软链到了当前文档仓库）

- `mllm-eval`：评测。见 [[EvalOverview]]
  `/home/alice/code/mllm-eval`（软链到了当前文档仓库）

- `文档仓库`：项目文档中心，即本文档所在目录
  `/home/alice/code/ResearchProjectWiki`
-->


### 路径规则
- 代码相关存放在 `{{代码根目录}}`
- 数据均存放在 `{{数据根目录}}`
- 代码仓库通过软链链接到文档仓库根目录下，而数据集和数据处理的重建产物通过软链链接到代码仓库的 `datasets/` 下。
- 输出路径统一放在 `{{输出根目录}}`，并通过软链链接到代码仓库的 `outputs/` 内，不要直接输出在仓库内的这个软链外，因为代码仓库所在的磁盘容量极其有限。

## 任务导航
- 数据集和数据处理：[[DataOverview]]
- 模型训练：[[TrainingOverview]]
- 评测：[[EvalOverview]]
- 横向技术路线（实验性）：
    - `[[YYYY-MM-DD 技术路线名称]]`
- 调研、背景比较、决策依据：[[ResearchNotesOverview]]

## 文档组织约定

### 调研笔记
`ResearchNotes/` 按主题分为 `Data/ Models/ Training/ Eval/ Benchmarks/ RelatedPapers/` 六个子目录，统一通过 [[ResearchNotesOverview]] 作为入口索引。新增调研笔记时，除了把文件放到对应子目录外，**同时要在总览的索引里加一条指向该笔记的 wiki 链接**。

### 已支持清单类文档
介于 Overview 和具体 Records 之间的**清单/规范类**文档（如"已支持的 benchmarks"、"数据 shard 索引格式约定"、"支持的训练配置"等），统一放在对应模块根目录下，命名为 `已支持的XXX.md` 或 `XXX约定.md`，并从对应的 Overview 里链接。

### 放弃的实验性技术路线
`ExperimentalTracks/abandoned/` 存放已放弃的横向技术路线。归档时保留原文档并在头部标注放弃原因、日期、关键结论链接。详见 [[ExperimentalTracks/abandoned/README]]。

## 注意事项
- 处理时可利用多进程加快速度
- 较大的如数十MB且通过脚本生成的文件需要加入gitignore，防止难以git push到远端

## 已调研，未采用
{{列出调研过但明确不采用的方向，附一句话原因；详细讨论放到 ResearchNotes/}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

- LLaVA-style 冻结 LLM 只训 projector：样本效率太低，DocVQA-zh 上 SFT 后仍落后 6 个点
- 以 InternVL 为 backbone：中文 tokenizer 与下游评测集不匹配，迁移成本高
- 直接用 GPT-4V 合成全部 SFT 数据：成本过高且风格过于单一
-->


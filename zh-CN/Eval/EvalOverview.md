## 评测集与指标
{{列出使用的评测集、对应指标、评测脚本入口；指向"已支持的 benchmarks"清单文档（如有）}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

| 评测集 | 指标 | 用途 | 脚本入口 |
| --- | --- | --- | --- |
| MMLU | acc (5-shot) | 通用知识 | `{{评测仓}}/scripts/eval_mmlu.sh` |
| GSM8K | acc (0-shot CoT) | 数学推理 | `{{评测仓}}/scripts/eval_gsm8k.sh` |
| HumanEval | pass@1 | 代码生成 | `{{评测仓}}/scripts/eval_humaneval.sh` |

### 命名与路径约定
- 评测结果路径：`{{输出根目录}}/eval/{run_name}/{benchmark}/`
- 结果文件：`metrics.json`（聚合指标）+ `predictions.jsonl`（逐样本）
- 已支持的 benchmarks 清单：[[已支持的benchmarks]]（如有）
-->

## 评测记录
{{按时间倒序列出评测结果，每条指向 Records/ 下的详细记录：被评模型、评测集、指标、结论}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

| 日期 | 被评模型 | 评测集 | 指标 | 详情 |
| --- | --- | --- | --- | --- |
| 2026-03-21 | 20260320-pretrain-baseline / step-20000 | MMLU | 0.512 | [[Records/20260321-mmlu-baseline]] |
| 2026-03-23 | 20260322-pretrain-bs2048 / step-10000 | MMLU | 0.498 | [[Records/20260323-mmlu-bs2048]] |
-->

## Eval sets and metrics
{{List the eval sets, their metrics, and the eval-script entry points; link to the "supported benchmarks" list doc (if present)}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

| Eval set | Metric | Purpose | Entry script |
| --- | --- | --- | --- |
| MMLU | acc (5-shot) | general knowledge | `{{eval repo}}/scripts/eval_mmlu.sh` |
| GSM8K | acc (0-shot CoT) | math reasoning | `{{eval repo}}/scripts/eval_gsm8k.sh` |
| HumanEval | pass@1 | code generation | `{{eval repo}}/scripts/eval_humaneval.sh` |

### Naming and path conventions
- Eval results path: `{{output root}}/eval/{run_name}/{benchmark}/`
- Result files: `metrics.json` (aggregated) + `predictions.jsonl` (per-sample)
- Supported benchmarks list: [[supported-benchmarks]] (if present)
-->

## Eval records
{{List eval results reverse-chronologically; each entry links to the detailed record under Records/: evaluated model, eval set, metrics, conclusion}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

| Date | Evaluated model | Eval set | Metric | Details |
| --- | --- | --- | --- | --- |
| 2026-03-21 | 20260320-pretrain-baseline / step-20000 | MMLU | 0.512 | [[Records/20260321-mmlu-baseline]] |
| 2026-03-23 | 20260322-pretrain-bs2048 / step-10000 | MMLU | 0.498 | [[Records/20260323-mmlu-bs2048]] |
-->

<!--
This is a placeholder example showing the typical shape of a single training record under Records/.
After forking this repo, you can delete this file, or keep it as a reference.
Filename convention: matches the run_name, as `YYYYMMDD-stage-shortdesc.md`.
The naming, creation timing, and archival rules for Records/ are managed by skills/project-doc-update;
the Agent will auto-create such records per the rules after a run and back-link to the corresponding Overview table.
-->

# 20260320-pretrain-baseline

## Purpose
Reproduce the main-line pretrain config as a baseline for later lr / batch-size sweeps.

## Key config
- backbone: Qwen2-VL-7B-Instruct (vision encoder frozen)
- data: filtered laion-zh subset, 120M
- 8×A100 80G, DeepSpeed ZeRO-2
- global bs 512 / per-device 8 / grad-accum 8
- lr 1e-5, warmup 2000 steps, cosine decay
- config file: /home/alice/code/mllm-train/configs/runs/20260320-pretrain-baseline.yaml

## Launch command
```bash
cd /home/alice/code/mllm-train
bash scripts/train_pretrain.sh configs/runs/20260320-pretrain-baseline.yaml
```

## Artifacts
- checkpoint: /home/alice/outputs/checkpoints/20260320-pretrain-baseline/
- training logs: /home/alice/outputs/logs/20260320-pretrain-baseline/
- wandb: https://wandb.ai/{{org}}/mllm/runs/{{run_id}}

## Conclusion
- step-20000 loss matches the reference implementation (diff < 1%); usable as a baseline
- Next step: scale batch to 2048, see [[20260322-pretrain-bs2048]]

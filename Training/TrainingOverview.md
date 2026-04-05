## Training setup
{{Describe the training paradigm (pretrain / sft / rl / ...), default config, launch script location, and checkpoint storage path & naming conventions}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

### Training paradigms
- pretrain: {{main-line pretrain stage — dataset / objective / typical epochs}}
- sft: {{instruction-tuning stage}}
- (add more stages as needed)

### Default config
- Model: {{backbone name and scale}}
- GPUs / parallelism: 8×A100, DeepSpeed ZeRO-2
- Batch size: global 1024 / per-device 16 / grad-accum 8
- Optimizer: AdamW, lr 1e-4, warmup 2000 steps, cosine decay
- Config directory: `{{code repo}}/configs/`

### Launch scripts
- Pretrain: `{{code repo}}/scripts/train_pretrain.sh`
- SFT: `{{code repo}}/scripts/train_sft.sh`
- Reads `configs/default.yaml` by default; per-run overrides go in `configs/runs/{run_name}.yaml`

### Checkpoint path and naming
- Storage path: `{{output root}}/checkpoints/{run_name}/step-{global_step}/`
- Symlink: code repo's `outputs/checkpoints/` → `{{output root}}/checkpoints/`
- run naming: `{YYYYMMDD}-{stage}-{shortdesc}`, e.g. `20260315-pretrain-lr-sweep-a`

### Supported list
See [[supported-training-configs]] (if present)
-->

## Training records
{{List runs reverse-chronologically; each entry links to the detailed record under Records/: run name, purpose, key config differences, conclusion}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

| run | purpose | key diff | conclusion | details |
| --- | --- | --- | --- | --- |
| 20260320-pretrain-baseline | reproduce baseline | default config | loss aligned | [[Records/20260320-pretrain-baseline]] |
| 20260322-pretrain-bs2048 | larger batch | global bs 2048 | faster but unstable | [[Records/20260322-pretrain-bs2048]] |
-->

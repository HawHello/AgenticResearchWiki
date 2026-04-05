<!--
这是一份占位示例，展示 Records/ 下单次训练记录的典型写法。
fork 本仓库后，你可以删除这个文件，或保留作为参照。
文件名约定：与 run_name 一致，形如 `YYYYMMDD-阶段-简短描述.md`。
Records/ 的命名、创建时机、归档规则由 skills/project-doc-update 统一管理，
Agent 跑完任务会自动按规则新建本类记录，并回链到对应 Overview 的表格中。
-->

# 20260320-pretrain-baseline

## 目的
复现主线 pretrain 配置，作为后续 lr / batch size sweep 的基线。

## 关键配置
- backbone: Qwen2-VL-7B-Instruct（冻结 vision encoder）
- 数据: laion-zh 筛选子集 120M
- 8×A100 80G，DeepSpeed ZeRO-2
- global bs 512 / per-device 8 / grad-accum 8
- lr 1e-5，warmup 2000 steps，cosine decay
- 配置文件：/home/alice/code/mllm-train/configs/runs/20260320-pretrain-baseline.yaml

## 启动命令
```bash
cd /home/alice/code/mllm-train
bash scripts/train_pretrain.sh configs/runs/20260320-pretrain-baseline.yaml
```

## 产出
- checkpoint: /home/alice/outputs/checkpoints/20260320-pretrain-baseline/
- 训练日志: /home/alice/outputs/logs/20260320-pretrain-baseline/
- wandb: https://wandb.ai/{{org}}/mllm/runs/{{run_id}}

## 结论
- step-20000 loss 对齐参考实现（差异 < 1%），可作为基线
- 下一步：扩大 batch 到 2048，见 [[20260322-pretrain-bs2048]]

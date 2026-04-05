## 训练方式
{{说明训练范式（pretrain / sft / rl / ...）、默认配置、启动脚本位置、checkpoint 存储路径与命名约定}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

### 训练范式
- pretrain：{{主线方法的预训练阶段，数据集 / 目标 / 典型轮数}}
- sft：{{指令微调阶段}}
- （如有其他阶段继续列）

### 默认配置
- 模型：{{backbone 名称与规模}}
- 卡数 / 并行：8×A100，DeepSpeed ZeRO-2
- batch size：global 1024 / per-device 16 / grad-accum 8
- optimizer：AdamW，lr 1e-4，warmup 2000 steps，cosine decay
- 配置文件目录：`{{代码仓}}/configs/`

### 启动脚本
- 预训练：`{{代码仓}}/scripts/train_pretrain.sh`
- SFT：`{{代码仓}}/scripts/train_sft.sh`
- 默认读取 `configs/default.yaml`，run 级别的 override 写在 `configs/runs/{run_name}.yaml`

### checkpoint 路径与命名
- 存储路径：`{{输出根目录}}/checkpoints/{run_name}/step-{global_step}/`
- 软链：代码仓 `outputs/checkpoints/` → `{{输出根目录}}/checkpoints/`
- run 命名约定：`{YYYYMMDD}-{stage}-{shortdesc}`，如 `20260315-pretrain-lr-sweep-a`

### 已支持清单
见 [[已支持的训练配置]]（如有）
-->

## 训练记录
{{按时间倒序列出 run，每条指向 Records/ 下的详细记录：run 名称、目的、关键配置差异、结论}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

| run | 目的 | 关键差异 | 结论 | 详情 |
| --- | --- | --- | --- | --- |
| 20260320-pretrain-baseline | 复现 baseline | 默认配置 | loss 对齐 | [[Records/20260320-pretrain-baseline]] |
| 20260322-pretrain-bs2048 | 扩大 batch | global bs 2048 | 收敛更快但不稳 | [[Records/20260322-pretrain-bs2048]] |
-->

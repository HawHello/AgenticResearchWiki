## 数据集
{{列出本项目使用的数据集：名称、规模、来源、用途；每个数据集指向 Records/ 下的详细处理记录}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

| 名称 | 规模 | 来源 | 用途 | 处理记录 |
| --- | --- | --- | --- | --- |
| imagenet-1k | 1.28M imgs | 官方下载 | 预训练 | [[Records/2026-02-10 imagenet 转 webdataset]] |
| laion-aesthetic-subset | 120M imgs | laion 官方 + 自筛 | 预训练 | [[Records/2026-02-22 laion 美学过滤]] |
-->

## 数据处理和存储
{{说明数据处理流水线、中间产物格式、存储路径与命名约定；贴上处理脚本入口}}

<!--
示例（填写时请删除本注释块，按项目实际情况改写）：

### 处理流水线
原始数据 → 清洗/去重 → 分 shard → 转 webdataset → 生成索引。
入口脚本：`{{代码仓}}/scripts/build_dataset.py`

### 中间产物与最终产物格式
- 中间 jsonl：每行一条样本，字段 `id / text / image_path / meta`
- 最终 webdataset：每个 shard 约 1GB，`tar` 打包，文件名 `{dataset}-{split}-{shard:06d}.tar`

### 存储路径与命名约定
- 原始数据：`{{数据根目录}}/raw/{dataset}/`
- 处理产物：`{{数据根目录}}/processed/{dataset}/{version}/`
- 软链：代码仓 `datasets/{dataset}` → `{{数据根目录}}/processed/{dataset}/{current_version}`
- 版本号命名：`v{YYYYMMDD}`，不可变；有新处理就起新版本

### 已支持清单
见 [[已支持的数据集]]（如有）
-->

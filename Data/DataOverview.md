## Datasets
{{List the datasets this project uses: name, scale, source, purpose; each dataset links to a detailed processing record under Records/}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

| Name | Scale | Source | Purpose | Processing record |
| --- | --- | --- | --- | --- |
| imagenet-1k | 1.28M imgs | official download | pretrain | [[Records/2026-02-10 imagenet to webdataset]] |
| laion-aesthetic-subset | 120M imgs | laion + self-filter | pretrain | [[Records/2026-02-22 laion aesthetic filtering]] |
-->

## Data processing and storage
{{Describe the data-processing pipeline, intermediate artifact formats, storage paths and naming conventions; link the pipeline entry script}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

### Pipeline
Raw data → clean/dedup → shard → convert to webdataset → build index.
Entry script: `{{code repo}}/scripts/build_dataset.py`

### Intermediate and final artifact format
- Intermediate jsonl: one sample per line, fields `id / text / image_path / meta`
- Final webdataset: ~1GB per shard, `tar`-packed, filename `{dataset}-{split}-{shard:06d}.tar`

### Storage paths and naming
- Raw data: `{{data root}}/raw/{dataset}/`
- Processed artifacts: `{{data root}}/processed/{dataset}/{version}/`
- Symlink: code repo's `datasets/{dataset}` → `{{data root}}/processed/{dataset}/{current_version}`
- Version naming: `v{YYYYMMDD}`, immutable; new processing means a new version

### Supported list
See [[supported-datasets]] (if present)
-->

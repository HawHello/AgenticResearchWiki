# Project Overview

## Project goal
{{In 3 sentences: what problem the project solves, what approach it takes, what effect you expect}}

Detailed background and overview: [[Introduction]]
Related work and differentiation: [[RelatedWork]]
**Target metrics and current status**: [[Target]]

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

We want to train a 7B-scale general-purpose Chinese multimodal model that fixes the obvious gap of existing open-source models on Chinese OCR + chart understanding.
Approach: on top of a general VLM pretrain, layer on a self-built high-quality Chinese document/chart instruction dataset for SFT.
Goal: match SOTA on CCBench / DocVQA-zh among open-source models of the same size.
-->

## Current main-line method
{{In 3 sentences: core approach of the current main line; put branches/experimental tracks under ExperimentalTracks/}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

Use Qwen2-VL-7B as the backbone, freeze the vision encoder, train only projector + LLM.
Two-stage training: first continue-pretrain with 120M image-text captions, then SFT with 2M self-built Chinese instructions.
Evaluate primarily on CCBench / DocVQA-zh / MMBench-cn.
-->

## Current defaults
- {{default model / backbone}}
- {{default dataset / data scale}}
- {{default training config: #GPUs, batch size, learning rate, etc.}}
- {{default eval sets / metrics}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

- Qwen2-VL-7B-Instruct
- pretrain: 120M image-text pairs (filtered laion-zh + self-collected); sft: 2M self-built instructions
- 8×A100 80G, DeepSpeed ZeRO-2, global bs 512, lr 1e-5, cosine decay
- CCBench / DocVQA-zh / MMBench-cn
-->


## Code, data, and output paths

- `{{data-pipeline repo name}}`: data processing. See [[DataOverview]]
  {{absolute path}} (symlinked into the current docs repo)

- `{{training repo name}}`: training. See [[TrainingOverview]]
  {{absolute path}} (symlinked into the current docs repo)

- `{{eval repo name}}`: evaluation. See [[EvalOverview]]
  {{absolute path}} (symlinked into the current docs repo)

- `docs repo`: the project documentation hub — the directory this file lives in
  {{absolute path}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

- `data-pipeline`: data processing. See [[DataOverview]]
  `/home/alice/code/data-pipeline` (symlinked into the current docs repo)

- `mllm-train`: training. See [[TrainingOverview]]
  `/home/alice/code/mllm-train` (symlinked into the current docs repo)

- `mllm-eval`: evaluation. See [[EvalOverview]]
  `/home/alice/code/mllm-eval` (symlinked into the current docs repo)

- `docs repo`: project documentation hub — the directory this file lives in
  `/home/alice/code/ResearchProjectWiki`
-->


### Path conventions
- Code-related content lives under `{{code root}}`
- All data lives under `{{data root}}`
- Code repos are symlinked into the docs-repo root; datasets and data-processing rebuild artifacts are symlinked into the code repo's `datasets/`.
- All outputs go under `{{output root}}`, symlinked into the code repo's `outputs/`. Do NOT write outputs directly into the repo outside this symlink — the disk hosting the code repo has very limited capacity.

## Task navigation
- Datasets and data processing: [[DataOverview]]
- Model training: [[TrainingOverview]]
- Evaluation: [[EvalOverview]]
- Experimental side tracks:
    - `[[YYYY-MM-DD track-name]]`
- Research, comparisons, decision rationale: [[ResearchNotesOverview]]

## Doc organization conventions

### Research notes
`ResearchNotes/` is split by topic into six subdirectories — `Data/ Models/ Training/ Eval/ Benchmarks/ RelatedPapers/` — all indexed via [[ResearchNotesOverview]]. When adding a research note, besides placing the file in the right subdirectory, **also add a wiki link to it in the overview's index**.

### "Supported list" style docs
For **list / spec**-style docs that sit between an Overview and concrete Records (e.g. "supported benchmarks", "data shard index format conventions", "supported training configs"), put them at the corresponding module's root, named `supported-XXX.md` or `XXX-conventions.md`, and link them from the module's Overview.

### Abandoned experimental tracks
`ExperimentalTracks/abandoned/` holds abandoned side tracks. When archiving, keep the original doc and add a header noting the reason for abandoning, the date, and links to the key findings. See [[ExperimentalTracks/abandoned/README]].

## Notes
- You can use multiprocessing to speed things up
- Large (tens of MB+) script-generated files should be added to gitignore to avoid trouble pushing to the remote

## Investigated, not adopted
{{List directions you investigated but explicitly chose not to adopt, with a one-sentence reason; detailed discussion goes into ResearchNotes/}}

<!--
Example (delete this comment block when filling in, and rewrite for your actual project):

- LLaVA-style: freeze LLM, train only projector — sample efficiency too low, still 6 points behind on DocVQA-zh after SFT
- InternVL as backbone: Chinese tokenizer mismatches our downstream evals, migration cost too high
- Synthesizing all SFT data with GPT-4V: cost too high and style too uniform
-->


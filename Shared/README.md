# Shared/

Cross-task technical notes live here — content that isn't owned by Data / Training / Eval alone, but that multiple modules will need to look up.

Typical content:

- Cluster / environment conventions (images, conda env, common ports, symlink rules)
- General tool-script notes (data/model download, checkpoint conversion, distributed-launch wrappers)
- Troubleshooting records (recurring CUDA / NCCL / DeepSpeed gotchas)
- Team-collaboration conventions (run naming, git branching, experiment dashboard location)

Keep each note as its own `.md`, linked in from [[Overview]] or the relevant module's Overview on demand.

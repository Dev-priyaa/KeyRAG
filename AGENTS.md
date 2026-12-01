1. Read PLAN.md and SPEC.md first. Cite the SPEC requirement IDs you implement.
2. Zero crates.io dependencies in the engine workspace.
3. unsafe only in kr-kernels, kr-capi, and the mmap module of kr-format, each block with a SAFETY comment.
4. Every optimized kernel has a scalar reference and a differential test.
5. No performance claim without a reproducible benchmark and its exact command.
6. Never weaken or delete tests to make them pass. Say so in the report instead.
7. Stay inside the brief's scope. List the non-goals you were tempted by in the report.
8. Conventional Commits. One milestone per branch, named phaseN/brief-NNN-short-name. After the scaffold commit, never push to main directly.
9. Never commit secrets, datasets, or build outputs. Never run sudo.
10. End every task with a REPORT: what changed, what you measured (with commands), open questions, anything you are unsure about.

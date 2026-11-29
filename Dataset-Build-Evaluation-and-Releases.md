# Dataset build, evaluation, and releases

`tutor-build` consumes dialogue rows and requires a verified-problem shard when any input row was generated. It checks integrity, deduplicates and decontaminates, then exports local chat JSONL and a manifest. Pass a previous manifest to preserve earlier split assignments for rows and problems. Held-out evaluation material is excluded from training splits. The rubric scores tutor behavior separately from structural validity.

```sh
cargo run --locked -p tutor-build -- build --family derivatives-pilot \
  --release v1 --rows dialogue-rows.jsonl --problems verified/problems.jsonl \
  --out datasets/derivatives-pilot
```

The append-only, hash-chained run log records generation and release evidence. The cadence guide defines when a family is paused. Hub export is tracked separately from the local build workflow.

Sources [build command](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-build/src/bin/tutor-build.rs), [dataset layout](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/datasets/README.md), [evaluation and heldout data](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/evals/README.md), [rubric](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/evals/rubric.md), [run log and cadence](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/docs/cadence.md).

# Student simulation and tutor policy

The simulator consumes a verified problem shard and produces attempts, rejections, and a manifest. It supports correction and confirmation modes and a seeded mixed mode. Correction examples carry a taxonomy-labeled misconception. The student attempt schema governs the output shape.

```sh
cargo run --locked -p tutor-generate -- simulate \
  --problems verified/problems.jsonl --out student-attempts
```

The dialogue policy asks the tutor to diagnose the attempt and escalate from a nudge to a targeted question and a worked step. The gold dialogues show how that policy appears in chat data. The teacher rights registry governs use of specific model variants and artifacts.

Sources [simulator implementation](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-generate/src/student.rs), [student schema](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/schemas/student-attempt.schema.json), [taxonomy](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/docs/taxonomy.md), [tutor policy](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/docs/tutor-policy.md), [gold dialogues](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/datasets/gold/README.md), [teacher rights](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/docs/rights.md).

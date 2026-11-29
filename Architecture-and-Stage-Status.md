# Architecture and stage status

```mermaid
flowchart LR
    A[Seeded problem] --> B[Cross-language verification]
    B --> C[Student attempt]
    C --> D[Tutor dialogue]
    D --> E[Dataset build and local export]
```

| Stage | Implementation at the pinned revision |
|---|---|
| Problem generation | `tutor-generate` dispatches seeded Rust and Julia generators. |
| Independent verification | `tutor-verify` checks Julia-generated answers in Rust and Rust-generated answers through the Julia worker. |
| Synthetic attempts | `tutor-generate simulate` creates schema-checked attempts from verified problem JSONL. |
| Tutor dialogue | The versioned tutor policy, schema, and gold example dialogues exist. The teacher client crate is a placeholder. |
| Release assembly | `tutor-build` accepts already-assembled dialogue rows and a JSONL file of verified problems. It runs checks, filtering, splitting, and local export. |
| Operations | `tutor-runlog` records append-only batch events. Repo CI checks taxonomy, rights, and verification surfaces. |

The historical Julia playground lives under `legacy/`. The active tutoring data pipeline uses the top-level Rust workspace and `math-julia/`.

Sources [workspace](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/Cargo.toml), [generator CLI](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-generate/src/bin/tutor-generate.rs), [builder CLI](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-build/src/bin/tutor-build.rs), [teacher crate](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-teachers/src/lib.rs), [legacy notes](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/legacy/README.md).

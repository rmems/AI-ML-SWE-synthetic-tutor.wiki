# AI-ML-SWE-synthetic-tutor

![A speech bubble, ascending steps with light bulbs, and a checkmark on a blueprint grid](assets/wiki-cover.png)

*Wiki refresh and cover illustration by Codex (OpenAI).*

The project prepares multi-turn tutoring data for model post-training. A dialogue begins with an independently verified problem and a synthetic student attempt. Tutor turns diagnose the attempt and follow a graded hint policy. Provenance ties the dialogue back to its problem, generator, verification, and applicable teacher and rights records.

The pinned revision implements seeded derivative problem generation, independent verification across the Rust and Julia boundary, procedural student simulation, and local export from assembled dialogue rows. The teacher client remains a placeholder. See [Architecture and stage status](Architecture-and-Stage-Status) for the implementation boundaries.

## Pages

- [Getting started](Getting-Started)
- [Architecture and stage status](Architecture-and-Stage-Status)
- [Problem generation and verification](Problem-Generation-and-Verification)
- [Student simulation and tutor policy](Student-Simulation-and-Tutor-Policy)
- [Dataset build, evaluation, and releases](Dataset-Build-Evaluation-and-Releases)
- [Curriculum, taxonomy, and rights](Curriculum-Taxonomy-and-Rights)

## References

- [Repository README](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/README.md)
- [Devin DeepWiki workspace page](https://app.devin.ai/wiki/rmems/AI-ML-SWE-synthetic-tutor?branch=main) (Devin sign-in may be required).

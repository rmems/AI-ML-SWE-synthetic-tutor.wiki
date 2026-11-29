# Problem generation and verification

The registry assigns each generator to a backend. Julia handles the polynomial, product, and chain derivative generators. Rust implements the binomial derivative generator. Stable generator choices and seeds make batches reproducible.

The Rust ZMQ request client talks to the Julia reply worker with the `tutor-math/1` envelope. The worker serves `ping`, `generate_problem`, and `verify_answer`. A problem is checked on the other side of the language boundary. Generation writes verified rows, explicit rejections, and a manifest.

Sources [generator registry](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-generate/src/lib.rs), [independent verifier](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-verify/src/lib.rs), [wire client](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/crates/tutor-wire/src/lib.rs), [worker protocol and generator map](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/math-julia/README.md).

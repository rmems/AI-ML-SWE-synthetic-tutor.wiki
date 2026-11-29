# Getting started

Use Linux or WSL with `libzmq3-dev` and `pkg-config`. The repository pins Rust and uses Julia for the math worker. Run commands from the repository root.

```sh
cargo test --locked
julia --project=math-julia -e 'using Pkg; Pkg.instantiate(); Pkg.test()'
```

Start the worker with `julia --project=math-julia math-julia/bin/serve.jl` before running the live bridge proof in another terminal.

```sh
cargo test --locked -p tutor-verify --test julia_bridge -- --ignored
```

The worker listens on `tcp://127.0.0.1:5557` by default. Use `TUTOR_MATH_ENDPOINT` to override it.

Sources [development setup](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/README.md), [toolchain pin](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/rust-toolchain.toml), [worker guide](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/math-julia/README.md), [CI](https://github.com/rmems/AI-ML-SWE-synthetic-tutor/blob/d5d4d282a62f839bafd3d890a58a5a914ed1aca9/.github/workflows/ci.yml).

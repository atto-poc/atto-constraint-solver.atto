# Verification Harness

`atto-constraint-solver` ships a zero-dependency Rust verification harness
under `harness/`. Run it with:

```sh
cargo test --manifest-path harness/Cargo.toml
```

## Arms

1. **Manifest validation** (`manifest.rs`) — parses `.atto.pkg.toml` with a
   hand-rolled TOML mini-parser and checks `schema_version`, the project name
   (`atto-constraint-solver`), the version, and that `source.roots` includes
   `src` with every root present on disk.
2. **Node model scripts** (`models.rs`) — runs each pinned `.mjs` model via
   node and asserts exit 0. This repository pins no model scripts, so the arm
   skips.
3. **z3 proofs** (`proofs.rs`) — runs each pinned `formal/*.smt2` through z3
   and compares results against pinned expectations. No proof is pinned yet,
   so the arm skips.
4. **Pinned Java guest** (`guest.rs`) — when `ATTO_COMPILER_CLASSES` and
   `ATTO_CLASSPATH_FILE` are set, runs the manifest entrypoint
   (`src/main.atto`, expecting `PASS constraint-solver`) and the fixture
   scenario `tests/scenarios/constraint_fixture.atto` (expecting
   `PASS constraint-fixture`) through the pinned compiler build, and checks
   `OresMain --check`. It skips otherwise; CI enforces it.

The guest arm mirrors `.github/workflows/verification-harness.yml`.
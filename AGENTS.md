# Notes for agents and contributors

The realtime audio graph. `leyline` compiles and runs it, `leyline-notes` helps with note events. On crates.io the graph is `leyline-audio-graph`.

Read [README.md](README.md) first: it says what exists today and what is planned. Do not use or document a planned API.

## Rules

- **The audio callback never allocates, frees, locks, waits or makes a system call.** Build what it needs beforehand and hand it over.
- **Every `unsafe` block has a safety comment.** The lint is on.
- **Refuse, never half-apply.** A change over a cap gives a typed error and changes nothing.
- **A changed ordering or lock-free part needs its loom model,** and the mutants must still be caught.
- **A change comes with the test that fails without it.**

## Before you push

```sh
bash .github/siblings.sh checkout
cargo fmt --check
cargo clippy --workspace --all-targets --locked -- -D warnings
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked
cargo test --workspace --locked --no-fail-fast
```

These are the commands of [the CI workflow](.github/workflows/ci.yml). `rust-toolchain.toml` pins the Rust version, and `rustup` installs it on first use.

The first command puts the sibling that the tests use at its pinned commit in the folder beside this repository. Do not run it over a sibling checkout that has your own work in it. `cargo fmt` is without `--all` on purpose: `--all` would also format the sibling.

For the concurrent parts:

```sh
RUSTFLAGS="--cfg loom" cargo test -p leyline --lib --release --locked loom
bash crates/leyline/scripts/mutants.sh
```

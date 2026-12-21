# Contributing

The rules of work on testkit, for people and coding agents alike. They
are written here and nowhere else: [AGENTS.md](AGENTS.md), the file
coding agents load by themselves, only points to this one.

## Building and checking

The crates build with the toolchain that `rust-toolchain.toml` pins.
Before pushing, run what CI runs
([ci.yml](.github/workflows/ci.yml)):

```sh
cargo fmt --all -- --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --locked --no-deps
```

The crates are checked by the tests of the repositories that use them
too. A change that a user's tests would notice, such as a strategy
that draws other values, is tried in that user first, through a
`[patch]` of the git dependency to a local clone.

## Documents and commits

Everything in the repository is written in English. Markdown is
wrapped at 72 columns and never runs past 80; a code block, a link or a
path that cannot be broken may run longer.

- Work reaches `main` through a pull request: CI green, the
  maintainer's review, the maintainer's merge.
- A commit is one change that builds and passes the checks by itself.
  A rename is a commit of its own.
- Its message says why the change is made and reads on its own, in
  lines of 72 characters; a `Validation:` paragraph lists the checks
  run, as commands. No attribution lines of tools or agents.
- The description of a pull request says what changed, which checks
  show it, and what the maintainer must decide.

## Stop and ask

An agent decides alone what these rules settle. It stops and asks,
with the evidence and the ways it weighed, when a change would alter
what a user's tests draw or count, when ways differ by a trade-off no
rule settles, and before anything that cannot be undone: a deleted
branch, rewritten history.

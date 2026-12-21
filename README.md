# testkit

Helpers of tests shared by the crates of
[musivum](https://github.com/musivum): Tessera and the parts that
leave it. Two crates, in one workspace, never published.

## alloc-count

The system's allocator, counting each thread's allocations and the
bytes they ask for, so that a test sees that a call allocates nothing,
or no more than a bound. A test binary that links it allocates through
it, and the crate under test stays free of the unsafe code an
allocator takes. It replaces the allocator of each test binary that
uses it, so a crate takes it under a cfg of its own and counts in a
run of its own:

```toml
[target.'cfg(count_allocations)'.dev-dependencies]
alloc-count = { git = "https://github.com/musivum/testkit" }

[lints.rust]
unexpected_cfgs = { level = "warn", check-cfg = ["cfg(count_allocations)"] }
```

```rust
#[cfg(count_allocations)]
#[test]
fn the_call_allocates_nothing() {
    let before = alloc_count::allocations();
    // the call
    assert_eq!(alloc_count::allocations(), before);
}
```

```sh
RUSTFLAGS="--cfg count_allocations" cargo test
```

## edgecases

Strategies for property tests over
[proptest](https://crates.io/crates/proptest), leaning to the edges
where integer code and batches break: values take the ends of their
type often, row counts lie around the borders of 64-row words, each
word of a mask has a density of its own, and the rows a check must
not read hold edge values. `property` runs a check over a strategy as
`proptest!` does, for checks written once over a generic width, and
keeps a failing case in `<file>.proptest-regressions` beside the
caller's file.

```toml
[dev-dependencies]
edgecases = { git = "https://github.com/musivum/testkit" }
```

`cargo doc --locked --no-deps --open` in a clone of this repository
documents every item.

## Depending on them

Both crates are git dependencies of tests. `Cargo.lock` pins the
commit; `cargo update -p edgecases` moves both, since they share one
source. A crate that is published may depend on them: Cargo leaves a
dependency of the tests without a version out of the packed manifest.

## History

The crates were made in [Tessera](https://github.com/musivum/tessera),
a PostgreSQL extension that runs parts of a query plan in batches, and
git keeps their history from there. Commits before "build: a workspace
of its own" build only in Tessera's workspace, and the revisions
their messages name, such as `HEAD~1` in a `Validation:` paragraph,
are Tessera's.

## License

BSD-2-Clause, in [LICENSE](LICENSE).

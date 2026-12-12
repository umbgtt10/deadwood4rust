# deadwood4rust

## Meaning

`deadwood4rust` is a `cargo` subcommand that finds the **deadwood** in a Rust
workspace: the public functions that only its tests reach. It resolves every
reference through rust-analyzer's semantic index, and counts as callers the
workspace's production code and that of the repositories which depend on it,
given as `--consumer` arguments.

The repository is a workspace. `core/` publishes as `deadwood4rust-core`,
library `deadwood4rust`: definitions, references, verdicts, the baseline --
`no_std`, safe, free of every technology. `cli/` publishes as
`cargo-deadwood4rust`: the command line, the indexer, the SCIP reader and the
adapters.

`docs/DESIGN.md` is the design, proposed on 2026-12-12, its decisions D1 to D7
open for the owner; `docs/ADRs/` holds the decisions and what forced them. Read
both before changing anything. Nothing is built before the owner settles the
open decisions.

## Boundary Rule

This repository is **SELF-CONTAINED**.

The LLM **SHALL NOT cross its boundaries without asking**.

That means:
- do not inspect, edit, or rely on files outside `deadwood4rust/` unless the
  user explicitly asks
- do not pull assumptions from sibling repositories or crates
- do not propose cross-repository changes by default

Running the tool over another repository, as a consumer or as the workspace
judged, reads it and never writes to it: a consumer is patched only in a
scratch copy.

## Quality Gates

Until slice 0 brings the gates (serge4rust's stage 2), every change passes:

`cargo fmt --check`
`cargo clippy --all-targets -- -D warnings`
`cargo test`

## Strict Rules

### Test preservation

**NEVER remove a test without explicitly asking the user first.**

### Assertion integrity

**NEVER relax a test assertion without explicitly asking the user first.**

### Test first

Every change starts with a test seen failing for the reason expected.

### No ignored tests, no regression files

No `#[ignore]`. `*.proptest-regressions` files are never committed.

### What only the owner does

Merging into `main`, publishing, tagging, re-recording a baseline, changing an
ADR, adding a dependency to `core`, reserving a crate name.

## User coding standards

- one object per file; a record -- public fields and derives, no behaviour --
  is a file of its own and has no test of its own
- do not use fully qualified paths; use `use` imports instead
- no re-export modules: every `use` names the module that defines the item
- integration tests only, under each crate's `tests/`, or `validation/tests/`
  when the subject is the whole tool
- no unnecessary comments in code
- no `&mut` input parameters; prefer return values (`&mut self` is allowed in
  traits and impl blocks)
- all dependencies injected through the single constructor, as traits where a
  test needs a fake
- only use `pub mod` in `mod.rs` and `lib.rs`
- one test file per source file, named `<source file name>_tests.rs`
- in `all_tests.rs`, reference test files one by one without `#[path = ...]`
- AAA (`Arrange`, `Act`, `Assert`) in tests, blank lines between the sections;
  `// Arrange & Act` or `// Act & Assert` where two merge
- the header of `docs/header.txt` on every Rust source file
- **test naming**: `<method>_<description>_<outcome>` where `<method>` is the
  function called in the Act section

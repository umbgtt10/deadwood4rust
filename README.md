# deadwood4rust

A cargo subcommand that finds the **deadwood** in a Rust workspace: the public
functions that only its tests call. Nothing in production reaches them, yet
their tests keep them green, covered and maintained, and the compiler never
warns about them, because to `rustc` a public function of a library is never
unused.

It resolves every reference semantically, through a semantic index of the
workspace, and counts as callers the workspace's own production code and the
production code of the repositories that depend on it, which are given as
arguments. A function that only a consumer calls is alive, and is reported as
such.

**In development.** This release reserves the names: `cargo-deadwood4rust`, the
subcommand, and `deadwood4rust-core`, the library it will be built from.
Neither checks anything yet, and the subcommand fails on purpose, so no gate can
take it for a pass.

## Licence

MIT -- see [`LICENSE`](LICENSE).

# deadwood4rust -- design

- **Status:** Proposed. Sections 1 to 4 are decided; decisions D1 to D7 (section 12) are open for the owner.
- **Date:** 2026-12-12

## 1. What it finds

One question, asked of every public function of a Rust workspace:

> **Does any production code reach this function, or only tests?**

A public function that only tests reach is **deadwood**. Nothing in production depends on it, yet it costs as much as
live code: its tests are kept green, it is counted as covered, a surviving mutant in it is answered with a stronger
test, and every refactor carries it along.

The verdicts, for each judged function:

| verdict | the function is reached by | reported as |
|---|---|---|
| **alive** | the workspace's own production code | nothing |
| **consumer-only** | production code in a consumer -- a repository that depends on the workspace -- and nothing in the workspace | information, naming the consumers |
| **deadwood** | tests, and no production code anywhere | an offence |
| **unreferenced** | nothing at all, not even a test | an offence (D6) |

## 2. Why nothing else finds it

- **The compiler cannot.** `rustc`'s `dead_code` lint judges what a crate cannot reach. A public function of a
  library is reachable by every crate that depends on it, so it is never dead to `rustc`, whoever calls it. A house
  rule that refuses `pub(crate)` -- the family's `public-or-private` -- makes every function shared between files
  public, so the lint never fires on any of them.
- **Every other gate rewards the tests.** `tested-public-api` (shuck4rust) asks that each public function be called by
  a test; coverage counts it as covered; a mutation tester counts its mutants killed. None asks whether anything else
  calls it.
- **Deleting it is the expensive path.** A refactor that removes a function's last caller would have to delete the
  function and its tests together, and a test is not deleted lightly. Leaving both in place costs nothing at the time.

## 3. How deadwood arrives

Measured on 2026-12-12 over the family's two protocol workspaces, by when each finding last gained or lost a
production caller. Four routes:

1. **Never called.** API written ahead of a need that never came: builder options for variants no deployment
   chooses, a proposer lookup no production path asks for. Some date from the workspace's first commit.
2. **Left behind by a replacement.** The largest group, and the most recent. A new component takes over a job -- a
   tally moved to a bookkeeping library, a hub recomposed, a validation split in six -- and the function that used to
   do it keeps its tests and loses its caller.
3. **Built test-first, wired another way.** A pure helper is specified by its tests; production then takes a different
   path and never calls it.
4. **Added for tests.** Setters and accessors on production types that only tests use to build or inspect values.

Most of these were written and refactored by coding agents, which write tests eagerly, refactor quickly, and do not
go back to ask who still calls what. The tool exists so that the commit removing a function's last caller is the
commit that is told about it.

## 4. Settled by the owner, 2026-12-12

- **Its own tool, not a rule** of shuck4rust ([ADR-ASeparateTool](ADRs/ADR-ASeparateTool.md)). The consumers must be
  fed as arguments, and the question is not a rule like the others: its answer depends on code the workspace does not
  own.
- **The consumers are arguments** ([ADR-ConsumersAreArguments](ADRs/ADR-ConsumersAreArguments.md)).
- **The name: deadwood4rust.** It names what the code is -- weight still carried -- and what to do with it: cut it.
  "casualty4rust" was weighed: it names the victim, and in these workspaces the victims of coding agents; it was
  rejected because a published tool's name should not claim a cause the tool cannot check.

## 5. What is judged

- **Functions:** a free `pub fn`, and a `pub fn` in an inherent `impl`. Exactly `pub`: `pub(crate)`, `pub(super)` and
  `pub(in ...)` are not public, and `rustc` already judges them.
- **Not judged:**
  - a method implementing a trait, and a trait's declared method: they are reached through the trait, which a
    reference to the trait's method does not attribute to one implementation;
  - `main`, and a function in a test target;
  - a function exported to a caller outside Rust -- `#[no_mangle]`, `#[export_name]`, `#[wasm_bindgen]`,
    `#[proc_macro]` and its kin -- whose callers no index can see.
- **Packages:** the workspace's members, less those the configuration leaves out (D7). A test harness -- an in-memory
  deployment, a fixtures crate, a contract kit -- exists for tests to call, and is left out; it is still read for the
  references it makes (D2).
- **Types, constants, traits and macros** are not judged in the first release. Functions are where the measured
  deadwood is.

## 6. What counts as a caller

A **reference** is any occurrence of the function that is not its definition and not an import (`use`): a call, a
method call, and a path naming the function as a value (`.map(Alu::add)`, a table of function pointers). A reference
from inside the function's own body -- recursion -- does not count.

Where the reference sits decides what it proves:

| site | counts as |
|---|---|
| a production file of the workspace: any member's `src/`, `build.rs` | production |
| a production file of a consumer | production, in that consumer |
| a test target (`tests/`, `benches/`, `examples/`), or an item under `#[cfg(test)]`, in the workspace or a consumer | test |

Under `#[cfg(test)]` is read from the source, not from the index: the index sees `cfg(test)` code as compiled, and
would otherwise count a test module inside `src/` as production.

Direct references only. If `a` is reached only from `b`, and `b` only from tests, then `b` is deadwood and `a` is
alive until `b` goes; the next run finds `a`. Following chains is reachability, which needs roots the tool cannot
know.

## 7. How references are resolved

Through a **semantic index**, not by matching names ([ADR-ResolvedNotMatched](ADRs/ADR-ResolvedNotMatched.md), D1):
`rust-analyzer scip <workspace>` writes every definition and every reference of a workspace, each resolved to the
symbol it reaches -- `<crate> <version> <module path>/impl#[Type]method().` -- in the SCIP format. The workspace and
each consumer are indexed on their own; a consumer's reference to a workspace function carries the same symbol as
its definition.

Matching by name and argument count was measured first and rejected: over the two protocol workspaces it found 46
and 26 functions where the index finds 86 and 62. Every function it found, the index found too, except those a
consumer calls. What it missed was hidden by a method of the same name and arity on another type -- `new`, `len`,
`view`, `hard_state` -- whose calls it took for theirs.

What the index cannot see:

- **code that is not compiled**: an item behind a feature that is off, or a `cfg` for another target. The shell
  enables every feature when it indexes (D1); a function reached only under another target's `cfg` is reported, and
  baselined if that is how it lives;
- **a function named in a string**: serde's `with`, `default` and `serialize_with`, and the like. Such a function is
  reported, and baselined;
- **a reference only a macro's expansion makes**, if rust-analyzer maps it to the macro's definition rather than to
  the call: it still counts as production when the macro is defined in production code.

## 8. Consumers

- `cargo deadwood4rust --consumer <path> [--consumer <path> ...]`: each a cargo workspace that depends on at least one
  judged package of this workspace.
- **A consumer that cannot be read is a run that cannot be made.** A path that is not a workspace, a consumer that
  depends on none of the judged packages, an index that fails: exit 1, naming which. A run against fewer consumers
  than were given would report as deadwood the functions those consumers call.
- **Which version of the workspace a consumer is read against (D3).** A consumer builds against the revision its lock
  pins, often behind: measured, one consumer 269 commits behind its workspace's main, one 16, and one 27 -- it follows
  main, but its lock last moved 27 commits ago.
  A function renamed since the pin would show the consumer's call under the old name and leave the new one deadwood.
  Recommended: index each consumer against the workspace as it stands, by a cargo patch of the workspace's packages to
  its checkout, applied to a scratch copy of the consumer -- never to the consumer's own files. The report states, for
  each consumer, the revision its lock pins and what it was indexed against.

## 9. Configuration, baseline, report

- **`deadwood4rust.toml`** beside the workspace's manifest: which packages are judged (D7), and nothing else for now.
  The consumers are not configured: they are arguments.
- **`deadwood4rust-baseline.json`**: the findings accepted when the tool arrived, keyed by symbol and verdict. A run
  fails on a finding the baseline does not hold. A baseline entry whose function is gone or alive again is reported as
  stale, and dropped when the baseline is re-recorded -- at the owner's word, as every baseline in the family.
- **Exit codes**, as the family's: 0 nothing beyond the baseline, 2 deadwood found, 1 could not run.
- **Report**, text and JSON: each finding with its symbol, file and line, its verdict, the test files that reach it
  and, for consumer-only, the consumers that do; a summary of judged, alive, consumer-only, deadwood, unreferenced,
  baselined and stale; the rust-analyzer that indexed, and each consumer's revisions.

## 10. Architecture

The family's shape: a technology-free core and a shell.

- **`deadwood4rust-core`** (library `deadwood4rust`), `no_std`, no dependencies, `#![forbid(unsafe_code)]`:
  definitions, references and their sites, the judgement of each function, the baseline and its comparison, the
  report's model. Plain data in, verdicts out; no file, process or index format.
- **`cargo-deadwood4rust`** (library `deadwood4rust_cli`), the shell:
  - the command line;
  - the workspace's layout from `cargo metadata`: members, their directories, their test targets;
  - an `Indexer` that runs `rust-analyzer scip` for the workspace and each consumer, side by side within a bound
    on jobs;
  - a SCIP reader that turns an index into definitions and references;
  - a source reader (syn) for what the index does not carry: `#[cfg(test)]` items, export attributes, the range of a
    function's body for recursion;
  - the consumer's scratch copy and its patch (D3);
  - configuration (TOML), baseline (JSON), the text and JSON reports.
- **`validation/`** runs the built subcommand over `fixture/`: a small workspace holding one function per case --
  alive, deadwood, unreferenced, a trait method, a function used as a value, a recursion, a `#[cfg(test)]` caller, an
  export attribute -- and a consumer workspace beside it.

## 11. Cost

Measured 2026-12-12, `rust-analyzer scip` 1.99.0, under a 24 GB memory cap:

| workspace | role | index | peak memory |
|---|---|---|---|
| protocol A | workspace, ~1,470 judged functions | 29 s | 2.6 GB |
| its deployment on boards | consumer | 45 s | 2.8 GB |
| its analysis repository | consumer | 14 s | 1.4 GB |
| protocol B | workspace, ~1,020 judged functions | 26 s | 2.8 GB |
| its deployment on boards | consumer | 20 s | 2.8 GB |
| its browser simulator | consumer | 13 s | 2.3 GB |

Reading the indexes and judging takes under half a second. A run is its slowest index when the indexes run side by
side, at about 3 GB of memory each.

What the two workspaces hold, judged as D7 recommends:

| | judged | deadwood | consumer-only | unreferenced |
|---|---|---|---|---|
| protocol A | 1,473 | 86 | 18 | 0 |
| protocol B | 1,017 | 62 | 8 | 0 |

## 12. Decisions for the owner

- **D1. The index: rust-analyzer's SCIP output.** Recommended, measured above. Its command line carries no stability
  promise, so the shell runs the `rust-analyzer` of the workspace's own toolchain -- the `rust-analyzer` component,
  pinned by its `rust-toolchain.toml` like the compiler -- records its version in the report, refuses a SCIP index of
  a protocol version it does not know, and enables every feature.
- **D2. A test harness's production code counts as a caller.** Recommended: yes. A deployment that runs the protocol
  integrates it, whoever drives the deployment. Measured on protocol A: counting it, 86 deadwood; not counting it,
  125 -- and saying which packages are harnesses would need a second list beside D7's.
- **D3. Consumers read against the workspace as it stands**, by a patch on a scratch copy (section 8). Recommended;
  the mechanism is proven by a spike before the slice that builds it. The alternative is each consumer as its lock
  pins it, with renames since the pin reported as deadwood.
- **D4. Where it runs.** CI checks out one repository; the consumers are others. Recommended: a gate of its own,
  `just deadwood` with the consumers' sibling checkouts, outside stage 2 -- which stays identical in CI -- and run
  before a merge onto main.
- **D5. A function only a consumer reaches is information, not an offence.** Recommended: it is alive, and the report
  says through whom.
- **D6. An unreferenced function is reported here too**, beside shuck4rust's `tested-public-api`, which reports it as
  untested. Recommended: yes -- it is deadwood whatever its tests say, and a workspace that skips that rule still
  wants it found.
- **D7. Which packages are judged.** Recommended: by path patterns in `deadwood4rust.toml`, every member judged
  unless a pattern leaves it out -- for the protocol workspaces `deployments/**`, `measurements/**` and
  `protocol/contracts/**`. The alternative, a list of package names, came to 6 and 11 entries.

## 13. How it is built

Slices, each gated and merged on its own; a plan with each slice's tests follows the owner's decisions.

0. The workspace, the gates (serge4rust), the hooks and CI; the toolchain gains the `rust-analyzer` component; the
   fixture's skeleton.
1. The core: definitions, references, sites, verdicts, the judgement -- over hand-built data.
2. The index: running rust-analyzer, reading SCIP, the layout, the source reader -- validated over the fixture.
3. Consumers: the arguments, the refusals, the scratch copy and its patch (after D3's spike).
4. Configuration, baseline, reports, exit codes. Release 0.1.0.
5. The protocol workspaces take it: each with its configuration and a baseline of what it finds, each finding then the
   owner's to cut, wire or keep.

## 14. Not in the first release

- **The dynamic variant:** a function production reaches, but only unit tests ever run -- integrated, never exercised
  as a system. It needs coverage data by test tier, as crap4rust's llvm-cov run has.
- **Reachability:** deadwood whose only callers are deadwood, found in one run instead of one per layer.
- **Items other than functions.**
- **Caching an index** by the tree it was built from.

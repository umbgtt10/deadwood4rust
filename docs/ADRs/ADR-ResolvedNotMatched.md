# ADR-ResolvedNotMatched

## Status

- **Status:** Proposed -- the design's D1, for the owner
- **Date:** 2026-12-12

## Context

A reference has to be tied to the function it reaches. shuck4rust's `tested-public-api` ties it by name and number of
arguments, read from syntax: cheap, deterministic, and wrong whenever two functions share both, which it accepts
because it errs toward silence.

## Decision

References are resolved by a semantic index: `rust-analyzer scip`, which records every definition and reference of a
workspace with the symbol each reaches. The workspace and each consumer are indexed separately; a consumer's
reference to a workspace function carries the same symbol as the definition.

## Forcing constraints / Evidence

Measured 2026-12-12 over the family's two protocol workspaces, judged as the design's D7 recommends, both ways:

| | by name and arity | resolved |
|---|---|---|
| protocol A: deadwood | 46 | 86 |
| protocol B: deadwood | 26 | 62 |

- Every function name matching found, the index found too -- except those only a consumer reaches.
- What name matching missed was hidden by a same-named method of another type: the protocol facade's
  `max_txs_per_block` passed because a limits type's `max_txs_per_block` is called; a dispatcher's `new` because
  production calls its `new_with_peers`. Eight such findings were checked by hand: all genuine.
- Across repositories, 3 of the 6 consumer calls name matching found were coincidences: a consumer's own function
  of the same name and arity.
- Reading calls only, name matching also accused functions passed as values -- 13 of one crate's 15 findings, an
  opcode table naming its arithmetic -- until it was taught paths. The index records them as references.

## Rejected alternatives

- **Names and arity**, reusing shuck4rust's finder: half the deadwood missed, and wrong across repositories.
- **`rustc` itself:** its `dead_code` lint does not judge public items, and nothing else in the compiler reports who
  calls a public function across crates.
- **Coverage:** answers whether a test ran a function, not whether production calls it. It is the basis of the later
  dynamic variant, not of this one.

## Consequences

- rust-analyzer's command line carries no stability promise. The tool runs the workspace's own toolchain's
  `rust-analyzer` component, records its version, and refuses a SCIP protocol version it does not know.
- About 30 seconds and 3 GB of memory for each workspace indexed; indexes run side by side.
- What the index cannot see -- uncompiled code, functions named in strings -- is listed in the design (section 7).

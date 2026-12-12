# ADR-ASeparateTool

## Status

- **Status:** Accepted
- **Date:** 2026-12-12

## Context

The question -- is a public function reached by anything but tests? -- was first framed as a rule for shuck4rust,
beside `tested-public-api`, its mirror: that rule asks whether a test calls each public function, this one whether
anything else does. shuck4rust already holds the call-site finder it would have reused, and rules there are cheap to
add.

## Decision

deadwood4rust is a tool of its own, with its own repository, configuration, baseline and release.

## Forcing constraints / Evidence

The owner, 2026-12-12: "I think this rule deserves a separate tool", because "we need to feed the consumer candidates
as arguments" and "it is not just a rule similar to the other ones". What sets it apart:

- **Its answer depends on code the workspace does not own.** Every rule of the house tools judges one workspace's
  text. This one is answered by the repositories that depend on the workspace as much as by the workspace: measured,
  18 and 8 functions of the two protocol workspaces are reached only by a consumer.
- **It can turn red with nothing changed.** A consumer that stops calling a function makes it deadwood in a workspace
  untouched. A house-rules gate is meant to be red only for the change under test.
- **It needs a precision the house tools do not afford.** Resolving each reference to the function it reaches takes a
  semantic index ([ADR-ResolvedNotMatched](ADR-ResolvedNotMatched.md)), about 30 seconds and 3 GB a workspace; the
  house tools read syntax in seconds.
- **Its finding is not a line that breaks a rule** but a function and who reaches it, fixed by deletion or by wiring,
  each the owner's call.

## Rejected alternatives

- **A shuck4rust rule over the workspace alone**, with an `external-callers` setting naming the functions that
  consumers reach. It keeps by hand a list the consumers can state themselves, and goes stale silently.
- **A shuck4rust rule that reads sibling repositories**: it breaks the house tools' boundary -- one workspace, one
  configuration -- and its name matching across repositories was wrong in 3 of the 6 cases measured.

## Consequences

`tested-public-api` stays in shuck4rust. A workspace adopting deadwood4rust adds a gate that reads more than its own
checkout ([DESIGN](../DESIGN.md), D4).

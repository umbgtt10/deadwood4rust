# ADR-ConsumersAreArguments

## Status

- **Status:** Accepted
- **Date:** 2026-12-12

## Context

A public function of a library may be reached only by the repositories that depend on it. Measured on the family's
protocol workspaces: a deployment on microcontroller boards is the only caller of a node's diagnostics read-outs and of the decoder of
its write-ahead records; a browser simulator, of another protocol's diagnostics. Judged on the workspace alone, each
would be reported as deadwood.

## Decision

The consumers are given on the command line, `--consumer <path>`, once for each. Each is indexed, and its production
references count as callers. A consumer that cannot be read stops the run with exit 1: a path that is not a cargo
workspace, a workspace that depends on none of the judged packages, an index that fails.

## Forcing constraints / Evidence

The owner, 2026-12-12: "we need to feed the consumer candidates as arguments". Which repositories depend on a
workspace is known to whoever runs the tool, not to the workspace: dependants are not listed in a manifest, and a
checkout of one is where its owner put it.

## Rejected alternatives

- **Consumers listed in the configuration:** paths into a particular machine's layout, committed.
- **A list of functions reached from outside, kept by hand:** see [ADR-ASeparateTool](ADR-ASeparateTool.md).
- **A run that skips a consumer it cannot read:** every function that consumer reaches would be reported as deadwood,
  and the report would not say why.

## Consequences

The verdict depends on which consumers were given; the report names them and the revision of the workspace each was
read against. A gate that runs the tool must have the consumers checked out ([DESIGN](../DESIGN.md), D4).

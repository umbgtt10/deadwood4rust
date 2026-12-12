# Architecture decision records

Each decision, what forced it, and what it costs. The design ([`../DESIGN.md`](../DESIGN.md)) says how the pieces fit;
these say why each is the way it is.

| ADR | status | decides |
|---|---|---|
| [ADR-ASeparateTool](ADR-ASeparateTool.md) | Accepted | a tool of its own, not a shuck4rust rule |
| [ADR-ConsumersAreArguments](ADR-ConsumersAreArguments.md) | Accepted | the consumers are given on the command line; one that cannot be read stops the run |
| [ADR-ResolvedNotMatched](ADR-ResolvedNotMatched.md) | Proposed | references resolved by rust-analyzer's semantic index, not matched by name |

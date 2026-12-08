---
name: principle-boundary-discipline
description: "Apply when wiring validation, error handling, or framework adapters. Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions."
disable-model-invocation: true
---

# Boundary Discipline

Parse raw inputs where they enter the system (CLI, config, network, storage). Give callers a domain value or a meaningful error, not a partially validated transport object. Keep framework details out of the business decision.

Ask what the first check actually proved. A parsed identifier does not need parsing again. Ownership read from a database, however, can change before a write. If a stale writer could overwrite the new owner's result, make the write conditional on the expected owner in the same operation. A second read followed by an unconditional write still leaves the race open.

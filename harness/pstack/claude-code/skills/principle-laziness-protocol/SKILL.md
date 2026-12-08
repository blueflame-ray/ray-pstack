---
name: principle-laziness-protocol
description: "Apply when refactoring, evaluating diff size, or tempted to add abstractions, layers, or signal threading. Bias toward deletion and the smallest change that solves the problem."
disable-model-invocation: true
---

# Laziness Protocol

Start with the behavior that needs to change. Can you remove a workaround, or does the standard library, platform, or an installed dependency already do the job? Use the first option that meets the contract, including its failure cases.

Put a decision where its owner already has the facts. Don't thread a flag through callers unless they actually need the distinction. Prefer the change a reader can follow in execution order; fewer lines are no bargain if they hide an ownership check or lose data.

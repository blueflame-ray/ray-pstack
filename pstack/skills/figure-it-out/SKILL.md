---
name: figure-it-out
description: "Design an auditable playbook when no narrower one fits: a large migration, an ambitious multi-part change, or work a human reviews after stepping away. Scales rigor to the task, runs a hypothesis loop, and logs decisions. Use for /figure-it-out or 'figure it out'."
disable-model-invocation: true
---

# Figure it out

If one read or reproduction will answer the question, do that and report the evidence. Use the workflow below for an explicit playbook request or a problem with several unknowns that must be resolved in order.

1. **Define done.** Name the observable result and what would disprove it. Inspect the affected path, estimate the scope, and surface any choice the user still owns before implementation. For a long run, show the proposed phases and the tradeoff that matters.
2. **Establish the baseline.** Try an existing test, command, or product interaction on an input whose result you know. Check that it can tell success from failure. Build a new check only for an observable gap. Capture the old result before changing what you'll compare.
3. **Order the work.** Put the riskiest unknown first. Split the work where a result can be checked independently. Use **architect** for consequential design choices; parallelize only where workers can own separate outputs.
4. **Test each hypothesis.** Predict what you should observe, make one change, then measure on the actual artifact. Inspect delegated outputs yourself. Where a worker could satisfy the check while missing the goal, use an independent judge or a counterexample. Fix a misleading check before trusting another run. Drop changes the evidence refutes.
5. **Leave a decision trail.** For long, unattended, or explicitly audited runs, use **show-me-your-work** as you go. Record the choice, evidence, and result, including failed attempts. Keep a working log local unless the requested delivery calls for sharing it.
6. **Check the whole result.** Exercise the original case on the real product, not just on a fixture. State what was verified, what failed, and what remains inconclusive. For a requested playbook, return the actual phases, checks, and decision-trail location if one was used.

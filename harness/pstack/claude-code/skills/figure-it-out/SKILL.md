---
name: figure-it-out
description: "Design an auditable playbook when no narrower one fits: a large migration, an ambitious multi-part change, or work a human reviews after stepping away. Scales rigor to the task, runs a hypothesis loop, and logs decisions. Use for /figure-it-out or 'figure it out'."
disable-model-invocation: true
---

# Figure it out

If one read or reproduction settles the task, take that path. When the result is genuinely uncertain, use the loop below yourself; the user shouldn't need to call out each step. A request for a plan stops at the plan.

1. **Define done.** Name the observable result and what would disprove it. Derive the target from the request and its existing contract. For a long run, state the approach and proceed within scope; only a missing user decision or explicit review stop needs a handoff.
2. **Establish the baseline.** Try an existing test, command, or product interaction on an input whose result you know. Check that it can tell success from failure. Build a new check only for an observable gap. Capture the old result before changing what you'll compare.
3. **Start with the riskiest assumption.** Pick the assumption whose failure would invalidate the approach. Use **architect** for a consequential design; split work across agents only where they can own separate outputs.
4. **Test each hypothesis.** Predict what you should observe, make one change, then measure on the actual artifact. Inspect delegated outputs yourself. Where a worker could satisfy the check while missing the goal, use an independent judge or a counterexample. Fix a misleading check before trusting another run. Drop changes the evidence refutes.
5. **Leave a decision trail.** For long, unattended, or explicitly audited runs, use **show-me-your-work** as you go. Record the choice, evidence, and result, including failed attempts. Keep a working log local unless the requested delivery calls for sharing it.
6. **Verify independently.** Check the outcome through an observation that doesn't rely on the implementation's own success signal. For example, after a retry returns OK, read the stored records after restart and check that each expected ID and value survived exactly once. Reuse an existing check if it makes that observation. Use an independent reviewer when judgment is needed, not as a substitute for running the check. If independent evidence isn't available, report the result as inconclusive.

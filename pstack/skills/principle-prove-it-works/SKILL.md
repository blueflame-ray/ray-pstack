---
name: principle-prove-it-works
description: "Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'"
disable-model-invocation: true
---

# Prove It Works

Check the thing you claim changed. For a mechanical rename, inspect the references and diff. For a bug, use the smallest check that distinguishes broken from fixed at the affected interface: run the same input before and after and record the observable difference. If a race is the claim, force the conflicting order; a hundred lucky passes don't show the losing write was prevented.

Start with an existing test or reproduction command. When a dedicated agent is available, have it run unit tests so the main conversation stays open for steering. Inspect the result, including what was selected and what failed. A green helper test, a cached output, or an agent's assurance doesn't prove a workflow it never exercised. Say what remains unverified.

---
name: principle-fix-root-causes
description: "Trace a failing case to the first wrong decision. Fix it where the facts are known; keep additional guards only for failures that can still occur."
disable-model-invocation: true
---

# Fix Root Causes

Fix the fault, not the place where it surfaced. The root cause is the first place the system did something it should not do, or failed to handle a state it should handle.

- Follow one failing input through its readers and writers. Locate the first point that discards a needed fact, creates invalid state, or mishandles a legitimate result. If the path is uncertain, observe the actual values.
- Fix that decision at its owner. Check other callers of that decision for the same failure. A downstream retry or fallback that makes the symptom disappear isn't evidence that the cause is gone.
- For each additional guard, name a case that still fails after the first fix. For example, an old worker can finish after a new worker takes over; checking ownership when work starts cannot protect the final write. Exercise that order and keep the write-time check if it prevents the overwrite.
- If the deciding fact took a deep dig, propose the cheap, always-on signal that would have shown it at first look.

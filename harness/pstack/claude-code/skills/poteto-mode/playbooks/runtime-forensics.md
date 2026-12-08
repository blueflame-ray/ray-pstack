### Runtime forensics

**You own the diagnosis. Instrument the live process, don't theorize from source.** The deliverable is a cited diagnosis, not a fix.

1. Capture the live signal on the matching surface via the control skill: a CPU profile for a spinning process, a heap snapshot for a leak, a CDP trace for a visual glitch. A real artifact, not a guess.
2. Reduce the artifact to the smoking gun: the function on the hot path, the retainer chain from the leaked object to a GC root, the loop firing without input. Parse large artifacts in a subagent (the **guard-the-context-window** principle skill), keep the reduced finding in the main thread. Pick each subagent's reasoning level for the job, per the Subagents section.
3. Distinguish the suspected cause from its nearest alternative. For example, take heap snapshots either side of the same interaction and compare the retained objects. Use a temporary probe on an isolated reproduction if needed; don't hotfix the live application to answer a diagnostic question.
4. Map the finding back to source: file, symbol, and the decision that allocated, retained or scheduled the work. If the evidence only locates a symptom, say what measurement would distinguish the causes.

**Reply:** what the capture showed, which mechanism that supports, the source location and artifact paths. Stop at the diagnosis unless a fix was requested.

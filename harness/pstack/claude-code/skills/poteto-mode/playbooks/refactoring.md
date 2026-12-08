### Refactoring

**Change the structure, preserve the behavior.** If the change needs a different user-visible result, that's a feature or a bug fix. Surface that choice instead of deciding it during cleanup.

1. Trace what callers rely on. Run a focused existing check against the old code. When coverage misses the contract, capture a representative input and output, stored state or side effect so you can replay it. For a mechanical rename, locating callers and checking their references may be enough.
2. Identify what will be easier to follow afterwards. Prefer removing a forwarding layer or moving a decision to its owner over inventing a new abstraction. Keep the main operation readable from entry to result. Similar checks aren't necessarily duplicates: a check before a slow operation and an ownership check before committing its result may protect different writers. Trace that order before removing either.
3. Move in small steps against the baseline. For an internal API, update all its callers and remove the old path together; look for names in strings and configuration too. Persisted identifiers and externally supported APIs are contracts, not dead references. Use **architect** if the new ownership is genuinely unclear, or **figure-it-out** for a large cross-cutting move. Delegate substantial migrations to the configured refactoring role with the contract and caller set.
4. Replay the same cases after the move. For a larger migration, compare the old and new outputs or state directly, including any supported older inputs and failure paths the refactor touches. Lint and type checks can't demonstrate equivalence. If you find an unrelated behavior difference, report it separately.

**Reply:** what is simpler to read now, what stayed the same for callers, and how you checked it.

### Feature

For an exact, unambiguous edit, make it and check the result. No design round is needed.

1. Trace the existing path from a real input to the result the user wants. Check whether an existing operation or type already does the job before adding one.
2. Settle choices that change what users see, who owns state or what's in scope. Look up code facts yourself. If a choice remains, explain the difference with one concrete example, recommend an option and wait. Once chosen, implement it without another design round. Use **architect** for a genuinely new contract or **interrogate** for a contested design.
3. Give coupled changes one owner. For substantial implementation, use the configured feature role with the files it owns, the expected behavior and a way to check it. Split independent deliverables across workers after their shared prerequisites are settled. Isolate their writes; when two writers must share state, design for the order their writes can actually arrive.
4. Put the decision in the code that knows the answer. Keep the main path readable in execution order; introduce a type, table or state machine when it removes repeated decisions or rules out invalid states. Update affected callers together without pulling unrelated cleanup into the diff.
5. Exercise the new behavior where people use it and check the existing behavior the change must preserve. A retry or interrupted write needs a check of the resulting state, not just a successful return. For PR delivery, use **Opening a PR**; a request for a local change ends with the verified diff.

**Reply:** what the user can do now, the check that demonstrated it, and any material limitation.

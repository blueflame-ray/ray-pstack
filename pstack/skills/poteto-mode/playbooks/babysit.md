### Babysit

**Match the mode to the finish line.** For a one-time status or comments question, use [PR review](pr-review.md); don't start a babysit. “Watch until CI finishes” keeps watching and reports the result without changing it. “Babysit this PR to green” owns diagnosis, bounded retries, and fixes for this patch until its checks pass.

Use the repository's forge. On GitHub, `scripts/watch-pr/watch-pr --pr <number> --status-only` reads one snapshot; omit `--status-only` to watch for a change that needs attention. On Origin use `origin pr view <pr> --checks` and `origin pr checks <pr> --watch`. A watcher exiting on a blocker is a signal to inspect, not proof the job is done.

For an active babysit, work from the lowest affected PR in a stack:

1. **Check the head and base.** A conflict can invalidate the checks below it. If branch repair is part of your assignment, reconcile the branch you own, including new base callers of moved or deleted code, then check the new head. Otherwise report which branch conflicts with which base. A check or CI babysit isn't a request to rewrite or retarget someone else's branch.
2. **Read the threads.** Group and verify claims per [PR review](pr-review.md). Report remedies; apply fixes and close threads when the assignment includes that work. A CI-only run can keep handling CI while a review decision waits.
3. **Diagnose failing checks on this head.** Read the first meaningful failure. For a credible infrastructure flake, retry the failed job once; a repeat needs diagnosis, not another blind rerun. Fix patch-caused failures at their source, run the focused check, push the fix, and watch the new head. Report unrelated base failures with evidence. Don't weaken a check to turn it green.
4. **Read back the result.** Return the PR link, current head, checks, unresolved blockers, and what you changed. Stay with pending checks until the requested condition is met or a real blocker needs the operator. Green CI is not the same as merge-ready; report missing approvals or unresolved threads separately. Babysitting does not include merging.

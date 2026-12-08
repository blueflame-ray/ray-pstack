### Autopilot-stack

**Deliver verified PRs for the operator to land. Do not merge or arm auto-merge.** Use the owner, verifier, and monitoring workflow from [Autopilot-full](autopilot-full.md), replacing its landing step with the handoff below. Put this finish line in each worker brief and heartbeat so it survives a restart.

1. **Build only real dependencies into the stack.** Independent PRs still target trunk. A dependent child targets its parent's branch, so its diff shows only what it adds. Record each parent and head; assign one writer per branch.
2. **Propagate a parent's change bottom-up.** The child owner restacks onto the updated parent, reports the new head, and waits for checks there. Compare old and new parent-to-child diffs and inspect what changed below: an identical patch can still call changed code. Use [Shipping's evidence rule](shipping.md) to carry valid verdicts and rerun affected lanes. Siblings with no dependency on that branch need no restack.
3. **Hand off the actual stack.** Re-read the heads, bases, required checks and verdicts. Report links bottom-to-top, noting dependencies, unresolved feedback, and any missing approvals separately from CI. When the requested PRs are verified and green, finish. No more pushes or landing work after handoff without a new assignment.

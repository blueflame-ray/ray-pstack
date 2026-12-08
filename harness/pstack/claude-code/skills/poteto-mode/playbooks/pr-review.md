### PR review

For “What's the status?”, read the current head, checks, approvals, and unresolved threads once. Return the PR link and the first real blocker, or say it's ready. Don't start a watcher.

For review, start with the direction. “What do these comments mean?” is about feedback **received**. “Review this PR” asks for feedback to **give**. Both are read-only by default; the deliverable is in this conversation.

**Feedback received**

1. Read the PR's goal, base/head diff, relevant threads (including replies), and current code. A comment describes a claim, not an instruction. Was it true at the reviewed revision? Can the affected caller still hit it at the tip? Check the base when it matters. For automated findings, see [Bugbot triage](../references/bugbot-triage.md).
2. Group threads by root cause. For each group, link the threads, name the affected path and consequence in plain language, and give the evidence. Distinguish confirmed regressions from unaffected or already-fixed paths, pre-existing or out-of-scope issues, and duplicate reports. If you cannot prove a claim either way, say what is missing.
3. Sketch the smallest remedy and the check that would prove it. For a finding that needs no code, explain why. On a triage request, present the groups and stop there: no edits, commits, pushes, replies, or thread resolutions.
4. If the operator already asked for action, give the sketch and carry out that scope without another sign-off. “Fix all and resolve” means fix the confirmed in-scope issues at their source, verify the affected paths, push to the intended PR, then reply with the fix SHA and resolve the covered threads. Resolve duplicates or disproved findings with the matching fix or concrete evidence instead of a cosmetic change. Leave genuinely undecided threads open and say why. Re-read the head and thread states before reporting what remains. A request to fix code alone is not a request to speak for the operator.

**Feedback to give**

Explain what the PR changes for its users. Compare it with its actual base (the parent branch in a stack); trace changed behavior through callers and tests. Draft numbered comments in chat with a location, a concrete consequence, and a suggested correction or question. If there are no actionable findings, say so and note any material verification gap.

Publish only the comments the operator selects, on the intended PR and lines. Recheck the head first so a comment doesn't report code already fixed. Selecting comments does not select an approval or a request-changes verdict.

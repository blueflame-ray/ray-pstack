### Session pickup

**You own the resume point. Read the prior trail, don't redo it.**

1. Locate the prior trail. A local transcript under the active workspace's `agent-transcripts/` directory (the system prompt names the path. Do not glob across `~/.cursor/projects/*/`, that crosses workspace boundaries and reads private chats from unrelated projects), a cloud-agent URL, or a pushed branch. Read the metadata overview and last messages first, then scan back for the decision points. Parse a long transcript in a subagent and keep the reduced timeline in the main thread (the **principle-guard-the-context-window** skill). Pick each subagent's reasoning level for the job, per the Subagents section.
2. Compare the prior decisions with the current branch, worktree and diff. Separate what was planned, what exists and what was verified on that version. A prior agent saying “passed” isn't the same as a result from the relevant check.
3. If asked where things stand, give the resume point and stop. If asked to continue, carry the user's earlier decisions and scope into the matching playbook. Reuse evidence that still applies; rerun a check when the artifact changed or the prior result doesn't establish the claim.

**Reply:** where the prior agent stopped, what you inherited vs redid (ideally nothing redone), the resume point, and the outcome.

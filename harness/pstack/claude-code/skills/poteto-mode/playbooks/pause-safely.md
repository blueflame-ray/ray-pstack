### Pause safely

**You own a clean stop. Leave a checkpoint a cold-start agent can resume from.** This is explicit only. On "keep going", "going to bed, keep going", or "don't stop", do not pause.

1. Stop at a safe boundary. Finish the current atomic step or back out of it. Start nothing new, and cancel any nested subagents.
2. Leave local work intact. Pausing doesn't require a commit, push or PR. If a checkpoint commit was requested, include only this task's edits and say whether they work.
3. Give the resume point: what's on disk, what passed, what remains, and the next action. Link an existing progress record if useful. Write a separate handoff file only if requested.

**Reply:** the resume point and any unverified or unfinished work. This is a pause, not a final report.

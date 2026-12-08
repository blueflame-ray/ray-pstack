### Opening a PR

Use when a PR is the requested deliverable or part of the agreed workflow. A local fix, investigation, or review can finish locally.

1. **Check the destination.** Confirm the repo, head, intended base, and whether a PR for that head already exists. Use the requested checkout; isolate parallel work in a worktree when needed. Stack on a parent branch only when the patch needs it.
2. **Check the patch a reviewer will see.** Compare against that base, keep unrelated changes out of the commits, and review the diff for unnecessary code (`/deslop` when available). Follow the repository's commit conventions. Don't rewrite an existing branch just to open a PR.
3. **Write for this repository.** Use the operator's instructions, contributing guide, and PR template for title, body, and draft/ready status. When they leave room, name the change in the title; use the body for why it matters, what changed, and what you verified (or couldn't). Use draft for work in progress, ready for work actually ready for review, unless directed otherwise.
4. **Open or update the intended PR** on the repository's forge (GitHub or Origin). Read it back and return the link, base, and draft/ready status. Opening alone doesn't start a babysit or authorize a merge.

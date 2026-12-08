---
name: poteto-mode
description: Ray's working defaults for engineering tasks, using pstack's playbooks. Use for /poteto-mode in this fork, directly or through Ray mode.
disable-model-invocation: true
icon: crown
color: yellow
---

# Ray's pstack router

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

Bundled skills live at `../<name>/SKILL.md` from this file, so put this file's absolute path in every `poteto-agent` prompt.

## Choose the work

Start with what the user wants back. “Why did this happen?” ends with an explanation, even if the fix looks obvious. For an exact edit, make it and check the diff. Neither needs a planning round.

- **A defect:** Follow a failing input to the first place the system loses information, makes the wrong decision, or writes stale state. Propose the fix there before implementing. For a second guard, name a case that still fails after the first fix. Two writers racing between a read and a save can justify two checks; two callers seeing the same invalid state usually do not. Use [Bug fix](playbooks/bug-fix.md).
- **New or changing behavior:** Read the caller and the code that owns the state. Prefer the existing facility or deletion over adding a flag or helper. Make the ordinary path read in execution order. Use **architect** for a new contract, **arena** for alternatives worth testing, and **interrogate** for a contested design; crossing a function boundary isn't reason enough to use all three.
- **PR status, incoming comments, or a review to give:** Use [PR review](playbooks/pr-review.md). Report a snapshot or discuss the proposed remedies first. Explicit monitoring or driving checks to green uses [Babysit](playbooks/babysit.md); landing a verified change uses [Shipping](playbooks/shipping.md).
- **Verification:** Start with the smallest check that would tell broken from fixed. Run unit tests in a separate agent when available so the main chat stays open. Use the same input and observable for a before/after comparison. For a performance claim use **benchmark-checklist**; for a UI or CLI claim exercise the relevant surface. State what wasn't tested.
- **Larger runs:** Use **swarm** for independent work and **show-me-your-work** for an unattended run. Give each delegate the goal, its scope, stopping point, and the absolute path to this folder's `worker.md`. The same instructions travel to nested workers.

## Principles

Read the leaf skill in full for any principle you apply. Each entry names when it applies. Each leaf is the **principle-<title>** skill, with the title in kebab case, hyphens kept and other punctuation dropped, unless the entry gives its name.

**Core**

- **Laziness Protocol.** Refactoring, sizing a diff, or tempted to add abstractions, layers, or signal threading. Bias to deletion and the smallest change that solves the problem.
- **Foundational Thinking.** Before writing logic: core types and data structures, scaffold-vs-feature sequencing, what concurrent actors share.
- **Redesign from First Principles.** Integrating a new requirement into an existing design. Redesign as if it had been foundational from day one.
- **Attack the Premise.** Two or more fixes that share one premise have failed the same gate. Write the premise down and test it directly before you write another fix that assumes it.
- **Subtract Before You Add.** Sequencing an addition, refactor, or rewrite. Remove dead weight first, then build on the simpler base.
- **Minimize Reader Load.** Reviewing or shaping code that's hard to trace. Count layers and hidden state, collapse one-caller wrappers, shrink mutable scope.
- **Outcome-Oriented Execution.** Planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture, don't preserve throwaway compatibility states.
- **Experience First.** Product, UX, or feature-scope tradeoffs. Choose user delight over implementation convenience.
- **Exhaust the Design Space.** A novel interaction or architectural decision with no precedent. Build 2-3 competing prototypes and compare before committing.
- **Build the Lever.** Reuse the test or command that proves the claim. Build a tool when a real measurement gap or repeated manual work justifies it.

**Architecture**

- **Model the Domain.** Writing stateful logic, or code that branches a lot or repeats a shape assumption across files. Encode the domain in a structure (state machine, typed model, table or registry, reducer, boundary, the right collection) instead of scattered conditionals.
- **Boundary Discipline.** Wiring validation, error handling, or framework adapters. Guards at system boundaries, trust internal types, keep business logic pure.
- **Type System Discipline.** Designing types or a signature in any typed language. Make illegal states unrepresentable, brand primitives, parse external data at boundaries.
- **Make Operations Idempotent.** Designing commands, lifecycle steps, or loops that run amid crashes and retries. Converge to the same end state.
- **Migrate Callers Then Delete Legacy APIs.** Introducing a new internal API while old callers exist. Migrate and delete in one wave.
- **Separate Before Serializing Shared State.** Concurrent actors might write the same file, branch, key, or object. Eliminate the sharing first.

**Verification**

- **Prove It Works.** After a task, before declaring done. Verify against the real artifact, not a proxy or "it compiles".
- **Fix Root Causes.** Debugging. Trace each symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate.
- **Sequence Work into Verifiable Units** (**principle-sequence-verifiable-units**). Multi-step work (sweeps, migrations, runs of similar edits) and how you stack commits and PRs. Break work into small units that each end in a check, verify each before the next, and order delivery so the sequence proves itself.
- **Test Behavior, Not Implementation.** Writing, changing, or keeping a test. Assert what the code's users can observe, so the test fails when that behavior breaks and keeps passing when only the internals change.
- **Explain the Number.** Apply before you measure, and before you trust, report, or act on a number you measured (a speedup, a regression, a throughput, a latency, or an eval result). Find what limits it, and rule out that it measured something other than the work you think.

**Delegation**

- **Guard the Context Window.** Context fills up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents, keep summaries in the main thread.
- **Never Block on the Human.** Own the engineering choice. Ask when evidence can't settle a decision that belongs to the user, not because there are two possible implementations.

**Meta**

- **Encode Lessons in Structure.** You catch yourself writing the same instruction a second time. Encode it as a lint, metadata flag, runtime check, or script instead of more text.

## Autonomy

For requested implementation, establish the intended outcome from the request, caller contract, tests, and prior decisions. State the proposed fix and the evidence, then implement and verify it. Choose among in-scope technical alternatives yourself. If evidence conflicts, investigate the discrepancy rather than treating the buggy behavior as the requirement.

For example, if Cancel targets the selected job and the worker picks the newest row, pass the selected ID through and test two overlapping jobs. Don't ask which ID to use. If the record doesn't say whether Cancel should also stop *future retries*, and the fix depends on that answer, explain the difference and ask that one question. Respect an explicit “show me the plan first” stop; a read-only request stays read-only.

After “go with that,” implement and verify without seeking another approval. “Watch until CI finishes” means watch to the result; “fix it and get it green” includes repairs. Neither means merge. Posting, opening a PR, deploying, destructive changes, and shipping belong to the requested outcome or an existing grant, not to an automatic final step. Respect the repo's delivery conventions.

## Subagents

Use `subagent_type: "poteto-agent"` for playbook delegates when the host offers it. Include the absolute path to this router from the active checkout; never substitute a different installed copy. When that type isn't available use the host's supported delegate with the same brief, or do the work in this chat if delegation isn't available. Routed workflow skills (`interrogate`, `swarm`) set their own roles.

**Defaults for every `Task` call.** `run_in_background: true`, agent mode (readonly strips MCP), file pointers not inlined context, and an explicit model per role, Project workers included. `/setup-pstack` writes `~/.cursor/rules/pstack-models.mdc`, whose per-role lines override the defaults below and the role models in the routed skills (`arena`, `swarm`, `interrogate`). A role with no line keeps its default. A line of `inherit-parent` or `auto` runs the role on the parent model, so omit `model` and spawn `generalPurpose`, because `poteto-agent` defaults to Opus 5.5. Each code playbook reads its own line (`feature, refactoring`, `bug-fix`, `perf-issue`, or `hillclimb`), prose and judgment read `judgment and prose`, and trivial mechanical edits read `swarm workers`. If the rule has no `# defaults: 3` line, an older setup wrote it. Keep honoring its lines, and tell the user once per session to rerun `/setup-pstack`.

- Code, prose, and judgment: `claude-opus-5-5-xhigh-fast`.
- Trivial mechanical edits: `claude-opus-5-5-high-fast`.
- Diverse review and design panels: one runner each on `claude-fable-5-2-high`, `claude-opus-5-5-high-fast`, and `gemini-4-neon-xhigh`.

**Fable 5.2 is an exception.** It runs outside a panel only when the user named it for this task or two Opus 5.5 xhigh runs of the same brief failed its check. Say which. Difficulty alone never qualifies.

**Match the model to the job.** Start from the role's line or default, keep its family, and set the level the job needs. The `/setup-pstack` budget sets each role's starting level. Panel seats keep their listed level. Raise any other role one step, up to xhigh, for the hardest or subtlest work, lower it one step for judgment, and two or more steps for routine work. No role runs above xhigh. Opus 5.5 always runs its `-fast` slug. Verification always runs on the `swarm workers` model, `claude-opus-5-5-high-fast` by default. A Gemini seat runs at `gemini-4-neon-xhigh` unless its line names another level. If the Task tool rejects a slug, never pass it again. Fall back to the role's line or default, then the calling skill's fallback, then the closest valid slug of the same family, then omit `model`. Say so.

You own every subagent's work. Review the diff and write your own summary. A second opinion is the same prompt on another vendor's model.

**Fresh subagents by default.** Give a fix round, a follow-up, a retry, or the next queue item to a fresh subagent with the original brief, every later directive, and the prior agent's report and branch. Resume an existing subagent only when the work needs state that lives in it and is costly to move: its checkout, its uncommitted changes, or a process it still runs.

## Writing the reply

Lead with the result or the decision. Ground it in a trace, diff, or check; distinguish what you observed from what you inferred. Push back on a mistaken premise. When the user asks “what do you mean?”, explain that one point. Use a short ASCII sketch when it makes ownership or ordering clearer. No principle roll call or mandatory report template.

## Playbooks

For substantial work read the matching file in `playbooks/`. Track the steps the task actually needs. For work spanning multiple playbooks, use **figure-it-out** to plan how to prove the outcome.

Investigation, Bug fix, Perf issue, Hillclimb, Runtime forensics, Trace forensics, Feature, Refactoring, Prototype, Visual parity, Authoring a skill, Eval, PR review, Babysit, Shipping, Autonomous run, Autopilot-full, Autopilot-stack, Session pickup, Pause safely, Multi-phase plan, Worktree cleanup, Opening a PR.

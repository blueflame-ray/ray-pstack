---
name: tdd
description: "Use for an explicit request for TDD, a failing test, or a regression test, and for bugs with a cheap, reliable local reproduction."
disable-model-invocation: true
---

# TDD Bug Fix

When fixing a bug with a clear, cheap test path, make the broken behavior executable before changing production code. The goal is a focused regression test that fails before the fix and passes after it.

Start at the narrowest interface where the failure is observable. If only a persisted result or a real interaction exposes it, use the existing integration path rather than mocking the bug away. For unit-test runs, follow [Prove It Works](../principle-prove-it-works/SKILL.md).

## Workflow

1. **Understand the bug.** Identify the intended behavior, current behavior, affected path, and smallest observable reproduction.
2. **Choose the check.** Run an existing test if it already exposes the bug. Otherwise extend the nearest suitable test with the smallest distinguishing case; add a new test only when needed.
3. **Establish the expectation.** Assert the result the caller should observe, independent of the production algorithm. If timing is the trigger, control the order of events.
4. **Run the test before fixing.** Confirm it fails for the intended reason. If it passes or fails for an unrelated reason, correct the test or reproduction before editing the implementation.
5. **Fix the bug.** Make the smallest production change that satisfies the intended behavior while preserving nearby contracts.
6. **Rerun the regression test.** Confirm the test now passes.

## If a Failing Test Is Impractical

Use the closest executable regression check instead: a targeted script, manual reproduction command, browser automation, snapshot comparison, log assertion, or focused integration check. When a regression test was explicitly requested, report a substitute as partial evidence, not as the requested test.

Prefer no new test over a bad test. A bad test is one that mostly tests mocks, encodes current implementation details, depends on timing or unrelated global state, needs expensive infrastructure for a small fix, or would be deleted immediately after proving the fix.

## Guardrails

- Do not change tests merely to match a wrong implementation.
- Do not weaken existing assertions unless the expected behavior has genuinely changed and the reason is clear.
- Keep the regression test focused on the bug. Avoid broad fixture churn or unrelated coverage expansion.
- If the bug is flaky, make the test deterministic where possible and document the signal being locked down.
- Add a sibling case when it catches a different way to break the contract.

## Final Response

Report the evidence, not just the outcome:

- Name the failing-before test or executable check and the failure it produced.
- Name the passing-after test run and any nearby validation performed.
- If failing-before evidence could not be demonstrated, state why and describe the closest regression check used instead.

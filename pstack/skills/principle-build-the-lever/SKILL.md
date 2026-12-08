---
name: principle-build-the-lever
description: "Choose a repeatable way to do or verify work. Reuse an existing command or test; build a tool when it removes material repetition or proves something otherwise unverified."
disable-model-invocation: true
---

# Build the Lever

Look for a command, test, or built-in operation that already does the work. For a one-off regression, an existing test with one new input may be all a reviewer needs. Give them the command and the result; don't wrap it in a script.

Build a tool when the existing path misses a concrete failure, a manual sequence is error-prone to repeat, or the tool itself was requested. For a migration, work one representative case by hand to establish the expected result. Run the automation on that case, compare the actual change, and check that a second run makes no unintended changes before applying it to the rest.

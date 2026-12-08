---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
disable-model-invocation: true
---

# How

Answer the specific question from the code. Start with a real caller or input and follow it to the decision or effect in question. For “where does this live?”, name the owner, what it knows there, and who calls it. If one call site settles it, stop there.

For a subsystem walkthrough, follow one representative request end to end. Add alternate paths only where they change the answer. A read-only delegate can trace an independent branch; check the cited code and give your own synthesis.

Lead with the answer, point to the evidence, and separate observed behavior from inference. A short ASCII sketch can clarify a handoff better than a catalog of modules. This is an explanation, not permission to change what you found.

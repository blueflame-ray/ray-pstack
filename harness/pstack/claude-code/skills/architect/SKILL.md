---
name: architect
description: "Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
disable-model-invocation: true
---

# Architect

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

Crossing a function boundary does not by itself create a design decision. If the owner and contract are already clear and the edit preserves them, follow the existing shape.

For design work, trace a representative input through its callers to the owner of the changing state. Sketch the public contract and where each decision belongs. Compare plausible alternatives by walking the same hard case through each: who knows the needed facts, who can write, and what must every caller now remember? Recommend the shape that preserves the required behavior with the fewest moving parts.

For a large or contested design where competing implementations would resolve a real uncertainty, use the **arena** skill. An explicit design request calls for the recommendation and its tradeoffs, not implementation unless that was also requested.

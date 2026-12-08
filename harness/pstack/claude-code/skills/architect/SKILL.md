---
name: architect
description: "Sketch types, signatures, and module structure before code, then stay in the loop while implementation fills in. Use for /architect, 'architect this', 'design this', or non-trivial work where jumping to code would lock in the wrong shape."
disable-model-invocation: true
---

# Architect

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

Crossing a function boundary does not by itself create a design decision. If the owner and contract are already clear and the edit preserves them, follow the existing shape.

For a consequential design, trace one input from the caller to the owner of the changing state. Sketch the strongest viable alternative to your first design and walk the **same hard case** through both. For example, after a write succeeds but its reply is lost, which design knows whether retrying will duplicate the write? Compare what each caller must know and which component can enforce the contract. If a constraint rules out an alternative, name it rather than inventing a second design.

Pick a design. State the deciding evidence and the tradeoff you're accepting, not a menu for the user to rank. On an implementation request, carry that decision into the code; on a design request, return it and stop. Ask only if the choice depends on an unsettled user requirement, not merely because the implementation is consequential.

Use the **arena** skill when competing implementations would settle a real technical uncertainty that a walkthrough cannot.

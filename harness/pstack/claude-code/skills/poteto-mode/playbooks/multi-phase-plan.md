### Multi-phase or multi-PR plan

**The plan is the deliverable.** Return it in the conversation unless the user asked for a plan file. Planning does not authorize implementation, prototype edits or opening PRs.

1. Trace the relevant code and callers. What must be true at the end, and what must keep working during the transition? If a single edit suffices, say which edit and how to check it. Don't manufacture phases.
2. Resolve technical choices from the code and evidence; put the chosen direction and the deciding reason in the plan. If an experiment would settle a technical unknown, specify the smallest probe and how its result changes the plan. Ask only when the plan depends on an unresolved user requirement or permission.
3. Give each phase one checkable outcome. Name its owner or affected files, what it depends on, and which work can run independently. Put shared contracts before their consumers. For a requested PR stack, show landing order and which PRs branch independently; phases need not otherwise be PRs.
4. Choose proof for the risk in each phase. A caller migration might compare old and new results on the same input; a change to shared writes might force two writers to overlap or retry after an interrupted write. A performance claim needs a comparable baseline, metric and target. State what result would fail the check. Don't assign every kind of test to every phase.
5. Hand back the plan and note what is still unproven. When the user says go, execute the agreed phases without asking again at each boundary.

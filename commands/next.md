---
description: "Show the next ready task with its acceptance criteria and business rules."
---

# Next Kodrudder task

User input: $ARGUMENTS (optional: spec id).

1. Run `npx -y kodrudder@0 task next --json` (add the spec id if one was given).
2. Present the task: its code (T-xx), goal, files, dependencies, proof of completion, and the full text of each acceptance criterion (CA-xx) and business rule (RM-xx) it covers.
3. Propose a short plan to implement it, with one test per acceptance criterion, each test named after its CA-xx.
4. When the proof of completion passes, run `npx -y kodrudder@0 task done <T-xx>` so that Kodrudder, the MCP server and the other tools know the next task.

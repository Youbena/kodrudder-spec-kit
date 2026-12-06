---
description: "Compare the code in this repository with the Kodrudder spec and list blocking gaps."
---

# Check the code against the Kodrudder spec

User input: $ARGUMENTS (optional: `--deep` for a rule-by-rule analysis by the AI model, which costs one Kodrudder credit, none with the user's own AI key).

1. Run `npx -y kodrudder@0 check $ARGUMENTS`.
2. Summarize the result: progress score, tasks done, partial and missing, items outside the spec, and every blocking gap first.
3. For each blocking gap, quote the rule or criterion (RM-xx, CA-xx), the file and line given as evidence, and propose the smallest fix.
4. If the code is right and the spec is outdated, say so and suggest updating the spec in Kodrudder ("Evolve") instead of bending the code.
5. Exit code 5 means blocking gaps were found: report it, do not hide it.

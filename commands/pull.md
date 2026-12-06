---
description: "Write the Kodrudder spec of this project into .specify/ and specs/ (Spec Kit format)."
---

# Pull the Kodrudder spec

Kodrudder writes a reviewed spec (business rules RM-xx, testable acceptance criteria CA-xx, data model, API, task plan T-xx) and exports it in Spec Kit format.

User input: $ARGUMENTS (optional: the Kodrudder spec id, `prj_…`).

1. Check that Node.js 20 or later is available (`node -v`). If not, stop and tell the user.
2. Check that the Kodrudder CLI is signed in: run `npx -y kodrudder@0 list --json`.
   - If it fails with an authentication error, tell the user to run `npx kodrudder login` (a browser opens, they click "Allow") or to set `KODRUDDER_API_KEY`, then stop.
   - If several specs are listed and no id was given, show them (id and title) and ask which one to use.
3. Run `npx -y kodrudder@0 pull <id> --format speckit`. It writes `.specify/memory/constitution.md` and `specs/001-<name>/` (`spec.md`, `plan.md`, `tasks.md`, `data-model.md`, `research.md`, `quickstart.md`, `contracts/openapi.yaml`).
   - If the output says a file was kept because it was modified locally (on a fresh project, usually `.specify/memory/constitution.md` written by `specify init`), show that file to the user and ask whether to replace it with the Kodrudder version. Only if they agree, run the same command again with `--force`. Never pass `--force` without asking: it overwrites local changes.
4. Show the files written. Do not edit them by hand: they are regenerated on the next pull. Spec changes are made in Kodrudder ("Evolve") and pulled again.
5. Remind the user that RM-xx, CA-xx and T-xx identifiers must be quoted as is in commit messages and test names.

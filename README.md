# Kodrudder extension for Spec Kit

Bring a reviewed [Kodrudder](https://kodrudder.com) spec into [Spec Kit](https://github.com/github/spec-kit), and check your code against it.

Kodrudder writes the spec of a software project from one sentence: business rules (RM-xx), testable acceptance criteria (CA-xx), data model, API and an ordered task plan (T-xx), read by an independent reviewer. This extension adds three commands to Spec Kit:

| Command | What it does |
|---|---|
| `/speckit.kodrudder.pull [spec-id]` | Writes the spec in Spec Kit format: `.specify/memory/constitution.md`, `specs/001-…/spec.md`, `plan.md`, `tasks.md`, `data-model.md`, `contracts/openapi.yaml` |
| `/speckit.kodrudder.next` | The next ready task, with the full text of its criteria and rules |
| `/speckit.kodrudder.check [--deep]` | Compares the code with the spec: done, partial, missing, outside the spec, blocking gaps first |

It also offers an optional `after_implement` hook that runs the check.

## Install

```bash
specify extension add kodrudder --from https://github.com/Youbena/kodrudder-spec-kit/archive/refs/tags/v0.1.1.zip
```

Requirements: Node.js 20 or later, and a Kodrudder account. Sign in once with `npx kodrudder login` (a browser opens, you click "Allow"), or set `KODRUDDER_API_KEY` in CI. The command line is included in the Solo, Pro and Team plans.

## Privacy

The commands call the Kodrudder command line (`npx kodrudder`), which talks only to `https://kodrudder.com` with your key. `check` reads the files of the current directory; `check --deep` sends code excerpts to the AI model, with the cost shown first.

## License

MIT © SMARTENA

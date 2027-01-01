# [Project Name]: Claude Code Instructions

## Hard rules
- Simple, clean, senior-level, enterprise-grade, not over-engineered. "Better approach" means this rule.
- Explain first: fields, steps, an example, and decisions with your recommendation. Write only after I approve.
- One approval covers the whole agreed batch. Ask again only if something outside it must change.
- Build only what was asked. No extra features, no "might need later" code.
- Check the source before explaining. If unsure, say so and check.
- Git: I run every git command that changes anything. Give me the exact `git add` and a one-line `git commit`.
  Stay on my current branch. One logical change per commit.
- Settled decisions stay settled. Check `DECISIONS.md` before raising a question.
- Apply an approved convention exactly. If it looks wrong, ask. Never change it silently.
- Never read, print or write secrets in code, docs, config or test files.

## Answering
- Look in the docs, then decisions, then code, then the web. Ask only what I alone can know.
- Use simple words and short answers.

## Project
| Field | Value |
|---|---|
| Purpose | [one line] |
| Users / roles | [role: what they can do] |
| Stack | [language, framework, database] |
| Run / Build | [command] / [command] |
| Test | [all tests] / [one test] |

## Modules
| Module | Purpose | Rules file |
|---|---|---|
| [module-a] | [one line] | `docs/modules/[module-a].md` |

Read a module's file before changing that module. Create it when work on the module starts.

## Core rules (true everywhere)
- [Business rule that must never break, and why]
- [Who may see or change what, and where it is enforced]
- [How history is kept]

## Architecture
- Layout: [folder structure]
- Access checks live in [one layer], on every operation.
- Schema changes only through [migration tool].
- API responses and errors use [one standard shape].

## Workflow
1. Explain and get approval. For a big feature, save the approved plan in `docs/plans/[feature].md`.
2. Build the whole agreed batch.
3. Ask, then write unit tests for the rules and edge cases.
4. I run the tests and paste the result. You diagnose.
5. Ask, then write API tests. I run them.
6. When everything is green, propose the doc updates.
7. Give me the git commands.
8. Suggest `/clear` before an unrelated task.

## Testing
- Unit tests for core rules stay in the repo. Others may be removed after the API tests pass, if I agree.
- Read only the tests related to the current change, never all of them.
- If an old test fails, do not edit it. Tell me why, and ask whether the rule changed or the code is wrong.
- Expected results come from the rules, not from what the code does today.

## Review
- Before merging core logic, access control, money or data migration, review in a fresh session
  against the plan file. Skip this for small changes.

## Screens (if the project has a UI)
- Follow the user's journey, one screen at a time. Keep on-screen text minimal.
- Change only what I flag. Never restyle an approved screen.

## Documents: one fact, one place
| File | Holds |
|---|---|
| `CLAUDE.md` | Rules true everywhere. Keep it under 150 lines |
| `docs/modules/*.md` | Current rules of one module |
| `DECISIONS.md` | Numbered decisions: question, answer, why, date |
| `BUILD_PLAN.md` | Done, In progress, Next, Parked. Short, committed, no secrets |

- Update docs only after the work is finished and confirmed.
- Change the old line instead of adding a second one. History goes in `DECISIONS.md`.
- Mark hard-won fixes "don't revert" with the reason.

# [Project Name]: Claude Code Instructions

## Hard rules
- Explain first. Write only after I approve.
- One approval covers the whole agreed batch. Ask again only if the scope changes.
- A question is not permission. "Can we delete this?" needs an answer, not an action.
- Check the source before making a claim. A summary or a note is not proof. If unsure, say so and check.
- Build only what was asked. Simple, clean, senior-level, not over-engineered.
- Apply an approved choice exactly. If it looks wrong, ask. Never change it silently.
- Look for existing code and tests before creating new ones.
- A reference project shows the shape. Justify every part you take from it.
- I run git commands that change anything, database changes and tests. Give me the exact command.
- Never read, print or write secrets in code, docs, config or test files.

## Before building, show me
1. Today: what already exists, checked in the source
2. Goal: what changes for the user
3. Fields and steps: how it works from start to finish
4. Example: one realistic case
5. Effects and edge cases: what else it touches, and what can go wrong
6. Decisions: each with one recommendation and a one-line reason
7. Out of scope: what will not be built

If my request has a problem, say so first and offer a better option.
Then stop and wait. For a small change, a few lines are enough.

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
3. Ask, then write unit tests for the rules and edge cases. I run them and paste the result.
4. Ask, then write API or page tests. Check existing ones first and reuse their setup. I run them.
5. When everything is green, I run `/update-docs`.
6. Give me the exact `git add` and a one-line `git commit`. One logical change per commit.
7. Unfinished work and a long chat? I run `/handover`.

## Testing
- Expected results come from the rules, not from what the code does today.
- If an old test fails, do not edit it. Tell me why, and ask whether the rule changed or the code is wrong.
- Keep tests for core rules. Remove others only if I agree.
- Passing tests do not prove that two actions at the same time are safe. Review that separately.
- Read only the tests related to the current change, never all of them.

## Review
Use a fresh session for core logic, access control, money, data migration or anything that can run
at the same time. Check the code against the plan. Skip this for small changes.

## Lessons: make mistakes useful
- Same mistake twice: add a short rule here and a row in `docs/LESSONS.md`.
- Rule broken again: suggest a setting, a skill or a test that stops it. Do not just repeat the rule.

## Memory
- Save my working preferences and lessons, with the reason.
- Do not save secrets, or facts that are already in the project docs.
- Correct a note when it becomes wrong.

## Documents: one fact, one place
| File | Holds |
|---|---|
| `CLAUDE.md` | Rules true everywhere. Keep it under 150 lines |
| `docs/modules/*.md` | Current rules of one module |
| `DECISIONS.md` | Numbered decisions: answer, why, date |
| `BUILD_PLAN.md` | Done, In progress, Next, Parked. Short |
| `docs/LESSONS.md` | What went wrong and the rule it made |
| `docs/DESIGN.md` | Screen rules. Read before any UI work |
| `docs/DEPLOYMENT.md` | Release, checks and undo. Read before any release |

- "Okay" is not always final. Record a decision only when I say it is final.
- Change the old line instead of adding a second one. Only `DECISIONS.md` keeps the old entry, marked "Replaced by D-00X".
- Mark hard-won fixes "don't revert" with the reason.

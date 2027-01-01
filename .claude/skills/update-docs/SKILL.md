---
name: update-docs
description: Update only the project documents affected by finished work, then check for outdated text.
disable-model-invocation: true
---

# Update the docs

## Before writing
- Continue only if the work is finished and confirmed: the tests are green, or I said it is done.
  If not, change nothing and say why.
- Search all docs for the old rule, name or number, so the list is complete.
- List what will change in each file. Wait for my approval.

## Choose the files
Did this work change something the file covers? If not, skip it.

| File | Update when | What goes in |
|---|---|---|
| `CLAUDE.md` | A rule true everywhere changed | The rule only, no history |
| `docs/modules/*.md` | A module rule or a "don't revert" fix changed | The current rule |
| `DECISIONS.md` | A decision was made or changed | Answer, why, date |
| `BUILD_PLAN.md` | A piece of work finished | One line, and what is next |
| `docs/LESSONS.md` | The same mistake happened twice | What went wrong and the rule |
| `docs/DESIGN.md` | I approved or rejected a screen pattern | The rule |
| `docs/DEPLOYMENT.md` | A release taught us something | Problem, cause, fix |

## Keep it small
- Keep each fact in one place. Refer to decisions by number.
- Change the old line instead of adding another.
- Describe what is built, never what is only planned.
- If you cannot find the exact place to edit, stop and ask.

## After writing
1. Search all docs once more for the old rule, name or number. If something outdated is in a file
   that was not on the list, ask me before changing it.
2. Give me the exact `git add` and a one-line `git commit`.
3. Report what was updated and what was skipped.

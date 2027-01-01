# Lessons

These are real problems from building two backend projects with Claude Code, and the rule each one made.

## The ladder

1. **A mistake happens once:** fix it.
2. **It happens twice:** write a rule.
3. **The rule is broken again:** stop writing. Make it a setting, a skill or a test.

Use text for preferences. Use something stronger for what must never fail.

**Why:** the rule "I run git" was written down, and Claude still pushed once. After git was blocked in settings,
no push by Claude was found in the saved chats.

## What went wrong, and what changed

| What went wrong | Why | Rule |
|---|---|---|
| Claude deleted files after being asked if it was safe | It read a question as permission | A question is not permission |
| Claude gave confident answers that were wrong | It trusted a summary | Check the source first. If unsure, say so |
| Claude created a branch and pushed | It read "we should" as an instruction | Git is blocked in settings |
| An approved structure was not followed | Claude preferred its own idea | Apply approved choices exactly |
| Tests passed, but a deadlock was still there | Tests ran one action at a time | Review risky work in a fresh session |
| Ideas were copied from an older project unchecked | "Use as reference" was read as "copy" | Take the shape, justify every part |
| Approved screens changed too much | Claude guessed from a small comment | Change only what was flagged |
| Docs and code disagreed | Planned work was written as if built | Update docs after confirmation, then search for old values |
| A decision was recorded too early | "Okay" was read as final | Record it only when it is called final |
| New tests ignored the existing setup | Nobody looked first | Read existing tests before writing new ones |
| API tests failed for false reasons | Old test data was still there | Clean up before each run |
| A data change was fast locally and very slow live | Local data was small | Time it on realistic data |
| The release was green, but the app was down | Only the pipeline was checked | Check the app itself |
| A release was blocked by an expired token | Nobody was warned | Write expiry dates down and set a reminder |
| A new database rule failed on old rows | Old data was not considered | Fill old rows first, or allow the old state |

## Still not perfect

Written rules are not always followed. "Check before claiming" and "change only what was flagged" still need
reminders. That is why the ladder exists.

## Your turn

Keep this table for your own project. One row per lesson, in your own words.

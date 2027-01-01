---
name: adopt
description: Bring this workflow into an existing project. Study the code, propose a short CLAUDE.md, and start with one small task.
disable-model-invocation: true
---

This is an existing project. Do not create, edit or delete anything until I approve.
Never change application code in this skill.

STEP 1: LOOK
- Check git status. If my own work is not committed, tell me and stop until I have committed it.
  Files just copied from this template are fine.
- Read the README, build files, folder layout and one typical feature from start to finish.
- Do not read the whole project. Do not open secrets or local config.

STEP 2: TELL ME
1. What the project does, its stack, and its run, build and test commands. Mark what you could not confirm.
2. The patterns the code already follows. Use them, do not replace them.
3. What is unclear. Write "unknown", never guess the reason behind old code.
4. At most 5 questions for me.

Wait for my answers.

STEP 3: PROPOSE
Show me, here in the chat only:
- CLAUDE.md with the [placeholders] filled and only the rules this project needs. If the project had its own
  CLAUDE.md, keep its rules, add what is missing from CLAUDE.template.md, and point out any conflict.
- One small real task to start with, and why it is a good first one.

STEP 4: STOP
Wait for my approval. After I approve, do only this:
1. Write CLAUDE.md. Remove CLAUDE.template.md if it exists
2. Create DECISIONS.md only if it does not exist, with only today's decisions, in this format:

   ## D-001: Can a completed task be edited?
   - Date: YYYY-MM-DD
   - Status: Active
   - Answer: No. Reopen it first.
   - Why: The completed record should stay reliable.

   Numbers never change. If a decision changes, mark the old one "Replaced by D-00X".

3. Create BUILD_PLAN.md only if it does not exist, with four headings: Done, In progress, Next, Parked. One line per item
4. Only if docs/LESSONS.md came from this template, replace it with a fresh one: the title, "The ladder" heading
   with its 3 steps, and an empty table (What went wrong, Why, Rule). Remove the original stories and all other text
5. Remove docs/EXAMPLE.md only if it came from this template. If you are not sure, ask me
6. Never touch the project's own README, LICENSE, docs or code

Show me the files and give me the git commands.

THEN, ONE TASK AT A TIME
- Before changing an old area, record what it does now with a few tests.
  Ask me which behaviour is correct and which is an old bug.
- Write a module file only for the module we touch.

Do not document the whole project, rebuild old decisions or clean up code we are not changing.

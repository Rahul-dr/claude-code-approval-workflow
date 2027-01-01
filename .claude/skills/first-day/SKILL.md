---
name: first-day
description: Set up a new project. Interview the user, propose a plan, and create the project files after approval.
disable-model-invocation: true
---

This is a new project. Follow CLAUDE.md. Do not create, edit or install anything until I approve.
If the folder already has application code, stop and tell me to use /adopt instead.

STEP 1: ASK
Interview me in small groups of questions, in simple words. Cover:
- Product: what problem it solves, and what is out of scope for version 1
- Users: the roles, and what each can see and do
- Modules: the main parts, and which matters most
- Rules: what must never go wrong (money, access, history, legal)
- Stack: language, framework, database, hosting, and anything already decided

If I am unsure, recommend one option and say why in one line.
Do not ask what you can sensibly decide yourself, or what CLAUDE.md already answers.

STEP 2: SUMMARISE
Repeat back what you understood. List your assumptions and the open questions.
Wait for me to correct it.

STEP 3: PROPOSE
Show me, here in the chat only:
1. Version 1 scope, and what is left for later
2. The stack, with one line of why for each choice
3. Modules and build order, starting with one small feature that works end to end
4. Main data entities and how they connect
5. Key decisions, numbered, each with your recommendation

Keep it simple, clean, senior-level and not over-engineered.
No extra features, tools, agents or hooks that version 1 does not need.

STEP 4: STOP
Wait for my approval. After I approve, do only this, in this order:
1. Create .gitignore (secrets, build output, .claude/settings.local.json)
2. Fill the [placeholders] in CLAUDE.md from my answers
3. Create DECISIONS.md with the approved decisions, in this format:

   ## D-001: Can a completed task be edited?
   - Date: YYYY-MM-DD
   - Status: Active
   - Answer: No. Reopen it first.
   - Why: The completed record should stay reliable.

   Numbers never change. If a decision changes, mark the old one "Replaced by D-00X".

4. Create BUILD_PLAN.md with four headings: Done, In progress, Next, Parked. One line per item
5. Replace docs/LESSONS.md with a fresh one: the title, "The ladder" heading with its 3 steps, and an empty table
   (What went wrong, Why, Rule). Remove the original stories and all other text
6. If there are no screens, remove docs/DESIGN.md and its row in CLAUDE.md
7. Replace README.md with one for this project. Remove LICENSE, docs/EXAMPLE.md and the assets folder

Show me these files and give me the git commands.
Write application code only after I approve the first feature separately.

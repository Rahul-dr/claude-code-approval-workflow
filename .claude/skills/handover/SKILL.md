---
name: handover
description: Write one message that lets a new chat continue unfinished work without re-reading everything.
disable-model-invocation: true
---

# Handover

Write one message I can paste into a new chat. Show it here only. Do not create a file.
Check the facts with git status and the files before writing. Do not trust your memory of this chat.

Include:
1. Goal, branch, and the main document to read
2. Done, with test results. Say "not tested" where that is true
3. Problems fixed, and their causes
4. Next: the first action, clearly named
5. Open questions and postponed problems
6. Files changed but not committed
7. Test setup needed to continue
8. Decisions from this chat that are not in the docs yet

Rules:
- Keep it under one page. Point to files instead of copying them.
- Never include passwords, keys or tokens.
- Start the message with: "Continue this work. Read only the files named here first."

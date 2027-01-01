# Claude Code Approval Workflow

A GitHub template for starting a new project with [Claude Code](https://claude.com/claude-code), where Claude explains first and you approve before anything is built.

<p align="center">
  <img src="assets/demo.svg" width="700" alt="Demo: Claude explains, you approve, Claude builds, you test and commit">
  <br>
  <sub>A made-up example</sub>
</p>

## Why it helps

- **You see the plan before the code.** Mistakes are cheaper to fix in a plan.
- **You control git.** Claude gives you the commands, and you run them.
- **Decisions are written down.** Settled questions are not asked again.
- **Docs stay current.** They are updated after the work is tested.

## How it works

```mermaid
flowchart LR
    A[Claude explains] --> B{You approve?}
    B -- No --> A
    B -- Yes --> C[Claude builds]
    C --> D[Test together]
    D -- Fails --> C
    D -- Passes --> E[Docs updated]
    E --> F[You commit]
```

## What is inside

| File | Purpose |
|---|---|
| `CLAUDE.md` | The rules Claude follows. The `[placeholders]` are filled in on the first day |
| `.claude/settings.json` | What Claude is blocked from doing, or must ask about first |
| `.claude/skills/first-day/SKILL.md` | The `/first-day` command, which sets up a new project. Only you can start it |

## How to start

1. Click **Use this template** and create your repo.
2. Clone it and open the folder in Claude Code.
3. Check `.claude/settings.json` (see [Settings to check](#settings-to-check)).
4. Type `/first-day`.
5. Answer the questions, correct the summary, and approve the plan.

Claude then sets up your project files. It writes application code only after you approve the first feature.

**Tip:** For big features, press `Shift+Tab` until plan mode is on, so Claude plans before it edits files.

## Main rules

- Explain first. Write only after approval.
- One approval covers the whole agreed batch.
- Build only what was asked.
- You run the tests and every git command that changes anything.
- Never read, print or write secrets.
- Update docs only after the work is finished and confirmed.

The full list is in [`CLAUDE.md`](CLAUDE.md).

## When to skip it

For a typo or a one-line fix, just ask Claude directly. This workflow is for features where a mistake would cost you time.

## Example

A made-up example, for a to-do app:

> **You:** Add a due date to tasks.
>
> **Claude:** I would add one optional `due_date` field. Example: "Pay rent, due 5 March".
> Decision: should past dates be allowed? I recommend no, because a new task should not start overdue.
>
> **You:** Approved.
>
> **Claude:** Built. Shall I write the unit tests?
>
> **You:** Yes. *(runs them)* All passed.
>
> **Claude:** I suggest adding the past-date rule to `docs/modules/tasks.md`. After that, run:
> `git add` with the changed files, then `git commit -m "Add due date to tasks"`

## Settings to check

**Git is blocked on purpose.** Claude cannot run `git commit` or `git push`, so nothing is saved to history or shared until you do it. Merge, rebase, reset, clean, restore and stash are blocked too.

To change this, edit `.claude/settings.json`. Move the `Bash(...)` and `PowerShell(...)` lines for a command from `deny` to `ask`, and Claude will ask you each time. Then update the Git rule in `CLAUDE.md` to match.

**Database.** Claude must ask before running `mysql`. If you use another database, change both `mysql` lines. For PostgreSQL, use `Bash(psql *)` and `PowerShell(psql *)`.

**Secrets.** Claude is blocked from reading `.env` files and `secrets` folders. These settings are a safety net, not full security, so keep real production secrets out of the project folder.

## License

[MIT](LICENSE). You may remove the `LICENSE` file from a project you start with this template, and you do not need to credit me.

This is a community project. It is not made by Anthropic.

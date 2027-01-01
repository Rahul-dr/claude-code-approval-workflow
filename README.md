# Claude Code Approval Workflow

A [Claude Code](https://claude.com/claude-code) template built from real mistakes. Claude explains, you approve, then it builds.

<p align="center">
  <img src="assets/demo.svg" width="700" alt="Demo: Claude explains, you approve, Claude builds, you test, the docs are updated and you commit">
  <br>
  <sub>A made-up example</sub>
</p>

## The idea

Most rule files tell Claude what to do. This one also shows **why each lesson was learned**, and what to do when a rule is not enough:

> Same mistake twice? Write a rule.
>
> Rule broken again? Make it a setting, a skill or a test.

See the real [lessons](docs/LESSONS.md), and [one feature from request to commit](docs/EXAMPLE.md).

## How it works

```mermaid
flowchart LR
    A[Claude explains] --> B{You approve?}
    B -- No --> A
    B -- Yes --> C[Claude builds]
    C --> D[You test]
    D -- Fails --> C
    D -- Passes --> E[Update docs]
    E --> F[You commit]
```

## Start

**New project**

1. Click **Use this template**, then clone your new repo.
2. Check `.claude/settings.json` (see [Settings](#settings)).
3. Open Claude Code in the folder and type `/first-day`.

**Existing project**

1. Commit your current work.
2. Download this repo as a ZIP, then copy `.claude/`, `docs/` and `CLAUDE.md` into your project. Do not overwrite your own files. If you already have a `CLAUDE.md`, copy this one as `CLAUDE.template.md`. If you have a `.claude/settings.json`, add these rules to it by hand.
3. Commit the copied files, so you can undo them easily.
4. Open Claude Code and type `/adopt`.

Nothing is created or changed until you approve.

## Commands

Only you can start these. Claude cannot run them by itself.

| Command | Use it when |
|---|---|
| `/first-day` | You start a new project |
| `/adopt` | You bring this into an existing project |
| `/update-docs` | A feature is finished and tested |
| `/handover` | The chat is long and the work is not finished |

## Every day

- Start with **"Continue from the build plan. Today's task is X."** Not "analyse the whole project".
- Ask **"Is this correct? Which is the better approach?"** before you approve.
- Run the tests yourself and paste the result.
- Start a new chat for a new task.
- Let Claude's memory keep your working preferences. Project facts belong in the docs.
- For a big feature, press `Shift+Tab` until plan mode is on.

For a typo or a one-line fix, skip all this and just ask.

## What is inside

| File | Job |
|---|---|
| `CLAUDE.md` | The rules Claude reads in every session. Short on purpose |
| `.claude/settings.json` | Blocks risky git commands and reading secrets |
| `.claude/skills/` | The four commands |
| `docs/LESSONS.md` | What went wrong, and the rule it made |
| `docs/EXAMPLE.md` | One feature, start to finish |
| `docs/DESIGN.md` | Rules for screens |
| `docs/DEPLOYMENT.md` | Release, checks and undo |

`DECISIONS.md` and `BUILD_PLAN.md` are created when you run `/first-day` or `/adopt`.

## Settings

**Git.** `commit`, `push`, `merge`, `rebase`, `reset`, `clean`, `restore`, `stash`, creating a branch (`git checkout -b` and `git switch -c`), and creating or merging a PR with `gh` are blocked on purpose. To change one, move its `Bash(...)` and `PowerShell(...)` lines from `deny` to `ask`, then update the git rule in `CLAUDE.md`.

**Database.** Claude must ask before running `mysql`. For another database, change both lines, for example to `Bash(psql *)` and `PowerShell(psql *)`.

**Secrets.** Claude is blocked from reading `.env` files and `secrets` folders. This also blocks `.env.example`, so create that file yourself.

These settings prevent accidents. They are not full security, because the same command can be written in another way. Keep real production secrets out of the project folder.

## Honest limits

- Written rules are not always followed. That is why the important ones are settings.
- It gives you more control. I have not measured whether it is faster.

## Contribute

Did Claude surprise you in a bad way? Open an issue with what happened, why, and the rule you made.

## License

[MIT](LICENSE). You may remove the `LICENSE` file from a project you start with this template, and you do not need to credit me.

This is a community project. It is not made by Anthropic.

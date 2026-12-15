---
name: task
description: Work one GitHub issue end to end — read the issue and the code it touches, plan and wait for the user's OK, branch, implement one feature, self-check, report, commit, open a PR with "Closes #N" (never merge). Use when the user types /task <issue number> [--dry-run].
argument-hint: <issue number> [--dry-run]
---

# /task — one GitHub issue, one feature

Arguments: `$ARGUMENTS` = the issue number, optionally `--dry-run` (or the words "dry run"): then do steps 0–2 only,
create nothing (no branch, no files, no commits), and end with the plan.

The project's own instructions (CLAUDE.md, AGENTS.md, CONTRIBUTING.md) always win over this skill. Never close or
quit the user's apps, never merge, never force-push.

## 0. Settings
Look in CLAUDE.md for a `## /task settings` section (format: README of this skill). Each missing key has a default:

| Key | Default |
|---|---|
| repo | `gh repo view --json nameWithOwner -q .nameWithOwner` |
| base | the repo's default branch (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`) |
| branch | `issue-<N>-<short-slug>` (lowercase, dashes, ≤ 40 chars) |
| check | the project's documented build / lint / test commands (CLAUDE.md, README, package.json, Makefile...); none found → ask once in the plan |
| test timeout | 600 s per command |
| risky | the issue has a `risky` label, or the change touches networking / security / data migrations / core architecture, or more than ~3 source files |
| report | the PR body only (if a report file is set, e.g. `docs/reports/latest.md`, also write it there) |
| language | the language the user writes in, for chat; code, commits and PRs in the repo's language |

## 1. Read
- `gh issue view <N> -R <repo> --json number,title,body,labels,milestone,state` (stop if it's closed or not found).
  The body holds the task and, ideally, its "Done when" / acceptance criteria. None there → derive them and mark them
  as yours in the plan.
- Read the real code it touches, only what's needed: the project map / docs → grep → the line ranges you need.
  Don't read generated, vendored or huge files whole.

## 2. Plan — then STOP and wait for the user's OK
Short, in chat:
- **Issue:** #N title, milestone, labels (say if it counts as risky, and why).
- **Files to change** (and new files), each with one line on why.
- **Approach:** a few bullets.
- **Risks:** what could break, and whether the reviewer (step 5) will run.
- **Done when:** the issue's checks as a numbered list, each marked **by code** (a test, a run, a probe) or
  **by hand** (needs the user: looks, feel, real devices, external services), plus anything the plan adds.
- **Out of scope:** what this task will NOT do (one feature only).
Wait for an explicit OK. Changes asked → revise the plan and wait again. `--dry-run` ends here.

## 3. Branch + implement ONE feature
- `git fetch -q origin`; branch from `origin/<base>`. Uncommitted user files stay untouched and out of every commit:
  check `git status` before you start and before each commit; stage files by name, never `git add -A` / `git add .`.
- Implement only what the plan says. Something else broken or tempting → note it for the report, don't fix it.
- Keep docs that describe the changed code true (file headers, the project map, guides) in the same commit.

## 4. Self-check
- Run the `check` commands and the tests the change can affect, each with a hard time limit
  (`timeout <s> <cmd>`, or on macOS without coreutils `perl -e 'alarm shift; exec @ARGV' <s> <cmd>`).
  Read long logs with grep / tail, never whole.
- Every "Done when" item: say plainly **checked by code** (which test / numbers showed it) or **needs your check**.
  Never call a by-hand item done from tests alone; screenshots or recordings help, but the user still checks.
- A test fails → fix it or report it with its output; never weaken a test just to make it pass.

## 5. Risky → reviewer once, before the report
If the task is risky (settings), first commit the task's files (the reviewer sees only what is committed), then run
ONE independent reviewer subagent with a fresh context: only the issue text and `git diff origin/<base>...HEAD`.
It checks every "Done when" item, the project's rules (CLAUDE.md), docs kept true, and obvious bugs.
Fix what it finds, re-run the affected checks, say in the report that it ran. Not risky → skip, and say so.

## 6. Report
At most ~40 lines:
- what changed; what was checked by code (with the numbers that matter, one table at most);
- **what the user must check by hand and exactly how** (steps, where to look, what is right / wrong);
- whether the reviewer ran; what you did on your own initiative; what you noticed but left alone (proposed issues);
- the issue title quoted, "done" or "partly: <what's missing>". The task is only done once the user has checked
  the by-hand items.
Put it in the PR body (step 7); if `report` names a file, write it there too and commit it with the code.

## 7. Commit + PR (never merge)
- One commit (or a few) with only the task's files; follow the repo's commit style and the session's attribution rules.
- `git push -u origin <branch>`; `gh pr create -R <repo> --base <base> --title "<issue title>"` with a body: the
  report, the by-hand checklist (`- [ ]` items), `Closes #<N>`. Give the PR URL.
- Never merge, never close the issue by hand: the user merges after checking.

## Follow-up rounds
The user tests and sends feedback → fix it on the same branch (no new plan unless the scope changes), re-run the
affected checks, update the report and the PR body, push. Risky and the change is large → run the reviewer again.

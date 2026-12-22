---
name: task
description: Work one GitHub issue end to end — read the issue and the code it touches, plan and wait for the user's OK, branch, implement one feature (feel and look tasks: a raw version for the user first), self-check, report, commit, open a PR with "Closes #N" (never merge). Use when the user types /task <issue number> [--dry-run].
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
| raw check | the quickest command that shows it starts without errors (used before a raw show, live.md 1) |
| knobs | how the user changes numbers while it runs, and where saved ones are (live.md 2); not set → pick what the stack has and say so in the plan |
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
- **Kind** (one word, decided by what the user has to judge):
  - **code**: logic, network, data, tools, docs.
  - **static**: a thing that doesn't move or react: a layout, a text page, a model, an icon.
  - **feel**: it moves, reacts or is controlled: physics, controls, animation, gestures, the flow of a screen.
  - **look**: colours, light, effects, materials, visual style.
  Feel or look → read [live.md](live.md) now: it adds the state table or the variants and the knobs to this plan, a raw
  show before the tests, and its own rules for rounds. Both at once → both parts; mostly code with one moving thing →
  feel for that thing only.
- **Files to change** (and new files), each with one line on why.
- **Approach:** a few bullets.
- **Risks:** what could break, and whether the reviewer (step 5) will run.
- **Feel spec** (only for feel tasks: controls, movement, physics, UX flows, anything that must "feel right"):
  5–10 lines: the controls / inputs, what it should feel like (a real thing or a product it's like), 3–5 numbers
  (speeds, limits, thresholds, timings), edge cases.
- **Done when:** at most 5 items, each a scenario the user will run (what to do → what should happen), marked
  **by code** (the test that replays it) and/or **by hand** (needs the user: looks, feel, real devices, external
  services). Only the issue's checks plus what the plan adds.
- **Out of scope:** what this task will NOT do (one feature only); each line is a future issue.
- **Open decisions:** what the issue leaves open, sorted as below. Now, not after the code.
Wait for an explicit OK. Changes asked → revise the plan and wait again. `--dry-run` ends here.
On OK: rewrite the issue body (`gh issue edit <N> -R <repo> --body-file <file>`) with the agreed feel spec, Done when
and Out of scope (feel / look: also the state table, the knobs and an empty round log), so the issue is the spec, not
the chat.

### Open decisions: what to ask, what to decide yourself
For every kind of task: in the plan, and again when something the user never specified turns up later or the task grows.

1. **Look first.** The issue, the project's docs, the same thing already in the product. Found → it isn't open.
2. **Sort the rest:**
   - **Ask** if at least one is true: the people who use it notice it as a rule (controls, permissions, what costs money,
     what gets deleted); it is hard to undo (other work builds on it, a data or network format, a public API); it goes
     against the docs or something the user said; it adds real work, a new system, a dependency or a new ability; two
     sensible answers give two different products.
   - **Decide yourself** if none is true and one line or one knob changes it later. A number of feel is always this: pick
     a start value and make it a knob.
   - Not sure which → ask.
3. **Send one list for approval**, numbered straight through both parts, not one question at a time:
   - **Your call**: at most 5, the most important first. Each: the question, options A / B (/ C), your pick and why in a
     few words, what it changes for the people who use it.
   - **I decided**: one line each, what and why. Any line can be overruled.
   - The user answers "ok" (all your picks) or only the differences ("2B, 6 no").
4. More than 5 for **Your call** → the task is too big: propose where to split it, instead of a longer list.
5. Until the answer, nothing is built that depends on **Your call**.
6. Write both lists into the issue body under "Decisions" (who decided, what), so nothing is asked twice. Overruled on
   something from **I decided** → things of that sort are **Your call** for the rest of the task.

## 3. Branch + implement ONE feature
- `git fetch -q origin`; branch from `origin/<base>`. Uncommitted user files stay untouched and out of every commit:
  check `git status` before you start and before each commit; stage files by name, never `git add -A` / `git add .`.
- Implement only what the plan says. Something else broken or tempting → note it for the report, don't fix it.
- **Feel / look: the raw show comes first** (live.md 1). Steps 4-7 start only after the user's "yes" to it.
- Keep docs that describe the changed code true (file headers, the project map, guides) in the same commit.

## 4. Self-check
- Run the `check` commands and the tests the change can affect, each with a hard time limit
  (`timeout <s> <cmd>`, or on macOS without coreutils `perl -e 'alarm shift; exec @ARGV' <s> <cmd>`).
  Read long logs with grep / tail, never whole.
- The "by code" tests replay the Done-when scenarios the way the user will run them, including repeating them and the
  unhappy paths (twice in a row, undo / redo, the other role or device), not only the happy path of what was built.
- Every "Done when" item: say plainly **checked by code** (which test / numbers showed it) or **needs your check**.
  Never call a by-hand item done from tests alone; screenshots or recordings help, but the user still checks.
- A test fails → fix it or report it with its output; never weaken a test just to make it pass.

## 5. Risky → reviewer once, before the report
If the task is risky (settings), first commit the task's files (the reviewer sees only what is committed), then run
ONE independent reviewer subagent with a fresh context: only the issue text and `git diff origin/<base>...HEAD`.
It checks every "Done when" item, the project's rules (CLAUDE.md), docs kept true, and obvious bugs.
Fix what it finds, re-run the affected checks, say in the report that it ran. Not risky → skip, and say so.
It reviews the version the user will check. Run it again after a feedback round only if that round touched risky
code or more than ~3 source files.

## 6. Report
At most ~40 lines:
- what changed; what was checked by code (with the numbers that matter, one table at most);
- **what the user must check by hand and exactly how**: the Done-when items only, at most 5 (steps, where to look,
  what is right / wrong), so one pass is enough;
- whether the reviewer ran; what you did on your own initiative; what you noticed but left alone (proposed issues);
- the issue title quoted, "done" or "partly: <what's missing>". The task is only done once the user has checked
  the by-hand items.
Put it in the PR body (step 7); if `report` names a file, write it there too and commit it with the code.

## 7. Commit + PR (never merge)
- One commit (or a few) with only the task's files; follow the repo's commit style and the session's attribution rules.
- `git push -u origin <branch>`; `gh pr create -R <repo> --base <base> --title "<issue title>"` with a body: the
  report, the by-hand checklist (`- [ ]` items), `Closes #<N>`. Give the PR URL.
- Never merge, never close the issue by hand: the user merges after checking.

## 8. Feedback rounds (after the user's check)
- Each round: the user's decisions go into the issue at once: a short comment ("Round N: …") and the body's spec /
  Done when updated. Then fix on the same branch, re-run the affected checks, a short report (step 6), update the PR
  body, push.
- A bug the user found → first a test that replays it (it must fail), then the fix.
- Something new the user asks for that isn't in Done when → propose it as a new issue; build it here only if the user
  says so.
- **Code / static:** at most 2 rounds. After that, say so and propose: merge what works, and open issues for the rest.
- **Feel / look:** no fixed number. The round log and the stop signals in live.md 5 decide when to stop.
- Changing the approach is a new plan (step 2), not a round.

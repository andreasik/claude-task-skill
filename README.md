# /task — a Claude Code skill: one GitHub issue, one PR

`/task 42` makes Claude Code work one GitHub issue end to end, with you in control:

1. **Read** the issue and only the code it touches.
2. **Plan** in chat (files, approach, risks, a short *feel spec* for feel tasks, at most 5 "Done when" scenarios
   marked *by code* / *by hand*, out of scope) — then **stop and wait for your OK**. On OK the issue body is rewritten
   with the agreed spec. `/task 42 --dry-run` stops here and creates nothing.
3. **Branch** from the base branch and implement **one** feature. Your uncommitted files are never touched or committed.
4. **Self-check:** build / tests with hard time limits; tests replay the Done-when scenarios (repeated, unhappy
   paths too); every check honestly marked *checked by code* or *needs your check*.
5. **Reviewer** (risky tasks only): one independent subagent with a fresh context reviews the diff against the issue.
6. **Report:** what changed, the numbers, exactly what you should check by hand.
7. **PR** with `Closes #42` and a checklist. **It never merges** — you merge after checking.

Feedback after testing? Just tell Claude: each round's decisions go into the issue, a bug you found gets a failing
test first, new asks become new issues, and after 2 feel rounds it proposes merging what works.

## Requirements
- [Claude Code](https://claude.com/claude-code)
- [GitHub CLI](https://cli.github.com/) (`gh`), logged in (`gh auth login`)
- A git repo with a GitHub remote

## Install

**One project:** copy `skills/task/` into your repo as `.claude/skills/task/`.

**All your projects:** copy it to `~/.claude/skills/task/`.

**As a plugin:**
```
/plugin marketplace add andreasik/claude-task-skill
/plugin install task@claude-task-skill
```

Then type `/task <issue number>` in Claude Code.

## Settings (optional)
Everything has a sensible default (the repo and base branch come from `gh`, the check commands from your docs).
To pin them, add this section to your project's `CLAUDE.md`:

```markdown
## /task settings
- base: main
- check: npm run lint && npm test
- test timeout: 300
- risky: label `risky`, or anything in src/net/ or src/db/
- report: docs/reports/latest.md
```

Any key you leave out keeps its default (see the table in `skills/task/SKILL.md`). Your `CLAUDE.md` rules always win
over the skill.

## Tips
- Write issues with a **"Done when"** list — the plan and the final report check every item.
- Label risky issues `risky` to get the independent review.
- Things that need a human (looks, feel, real devices) are never reported as done from tests alone.

## License
MIT

---
name: health-check
description: Check the workspace for things that break quietly. Use when the owner says "health check", "check my setup", "is anything broken", "anything stale", "check my guard", "run the guard test", or once a month. Looks for dead paths, keys in files, stray files, an oversized rules file, old memory notes and scheduled jobs that stopped. It reports and asks. It does not fix anything by itself.
---

# Health check

Most problems in a setup like this don't announce themselves. A renamed folder, a job that stopped, a key left in a file. This looks for them.

## Hard rules

1. Change nothing during the check. (The guard test writes one small temporary file and removes it. If the stray file gets created, delete it.)
2. Never print a key or password. Name the file and line only.
3. Report in one screen. A table, not an essay.
4. Say "not checked" for anything you could not check. Do not mark it fine.
5. After the report, offer fixes one at a time and wait for a yes on each.

## Checks

| # | Check | How |
|---|---|---|
| 1 | The stray-file guard works | Run the guard's self test: `sh .claude/hooks/selftest.sh`. Then try once to create `test-stray-file.md` at the top level with the normal file-writing tool. It should be stopped. If it gets created, delete it and report that the guard is not switched on |
| 2 | Settings are intact | Read `.claude/settings.json`. It is valid, the `deny` and `ask` lists are still there, and every file path in it points at a file that exists |
| 3 | The map matches the folder | Compare `.claude/hooks/allowed-at-top.txt` with what is actually at the top level. List anything present but not on the map, and anything on the map that is gone |
| 4 | Rules file is still short | Count lines in the top-level `CLAUDE.md`. Over 80 is a finding |
| 5 | Tables are current | Every top-level folder except `.claude/` and `.git/` has a row in WHAT GOES WHERE. No row points at a folder that is gone |
| 6 | No keys in files | Search the workspace, except `.claude/` and `playbook/`, for values that look like keys or tokens, and for the words key, token, secret, password followed by a value |
| 7 | Memory notes are healthy | Count the notes. List any that mention a file or folder that no longer exists. List pairs that contradict each other. Check that the index is under 200 lines and 25 KB, since only that much loads |
| 8 | Decisions index is in step | Every note in `decisions/` other than `index.md` has a row in `decisions/index.md` |
| 9 | Inbox is not piling up | Count lines in `inbox.md` with no tag, and lines tagged `[do]` or `[decide]` |
| 10 | Scheduled things are running | For each item under "Things that run by themselves" in `about-my-business/tools.md`, find its record of runs and report the last one. If there is no record, that is a finding |
| 11 | Tools can be handed over | Each tool folder (in a step's `tools/` or in `systems/`) has a README, and none contains a keys file |
| 12 | Nothing half-renamed | Search for folder names mentioned in `CLAUDE.md`, `rules/` and skills that do not exist |
| 13 | Folders are shallow, steps are whole | List the folders inside each business area. More than 3 levels deep is a finding (the area folder itself does not count). So is reference material and working files mixed in one folder, a step folder with no `CONTEXT.md`, and the same file kept in two steps |

If the owner only said "check my guard" or "run the guard test", do check 1 alone. Show the self test's last line, any line that says FAIL, and whether the stray file was stopped. If the self test passes but the stray file was created, the guard is not switched on: say so, and offer to look at `archive/starter-kit/SETUP.md` step 4 to see why.

## The report

```
Health check, <date>

| Check | Result | What I found |
|---|---|---|
| Stray-file guard | fine | self test passed, stray file stopped |
| No keys in files | NEEDS YOU | systems/x/config.json line 12 |
| ...

Needs you: <count>.  Not checked: <count>.
```

Then: "Want me to walk through the ones that need you, one at a time?"

## Fixing

For each finding the owner wants fixed: say what you will change in one line, wait for a yes, do it, and run that one check again. Changes to `CLAUDE.md`, settings or guards will ask for permission. That is expected.

A key found in a file is fixed in this order: the owner changes that key at the service it belongs to, stores the new one in their password manager, and only then is the old value removed from the file.

## Not this skill's job

Checking the owner's personal Claude settings outside this folder. Reviewing code quality. Auditing costs.

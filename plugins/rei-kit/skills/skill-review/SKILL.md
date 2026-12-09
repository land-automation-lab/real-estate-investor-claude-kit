---
name: skill-review
description: "\"review this skill\", \"audit [skill]\", \"check my skills\", \"is this skill ready\", \"pre-deploy check\", \"any stale skills\", \"are my skills in the right place\". Use when a skill, new or changed, needs checking for three things: clashes with other skills, file paths that do not exist, and stale or misplaced skills across the whole set. Do NOT use for building, editing, testing or rewriting a skill, or for its writing quality or trigger wording (use the skill-creator plugin)."
---

# Skill Review

Checks one skill, or all of them, for what is hard to see from inside a single skill: two skills that fire on the same request, file paths that are not there, and skills that are out of date or in the wrong folder.

The skill-creator plugin covers writing quality, test runs and trigger wording. Do not repeat that. If you see a writing problem, name it in one line and point to skill-creator.

## Inputs

- The owner's ask: one skill name, or a sweep ("check my skills", "any stale skills").
- The target `SKILL.md` and every file in its folder.
- For clashes: the name and description of every other skill the owner can trigger. They are in `.claude/skills/*/SKILL.md`, in each business area's `.claude/skills/*/SKILL.md`, and in the skill list of this chat (plugin skills too).
- For stale tools: `about-my-business/tools.md`, the list of tools the owner uses now and any they dropped.

## Process

"Review X" or "is X ready" means one skill: run checks 1 and 2, plus the stale-tool part of check 3. "Check my skills" or "any stale skills" means a sweep: run check 3 on the whole set, then checks 1 and 2 on the worst few it finds.

### Check 1: Clashes

Read the target's description next to every other skill's description. Descriptions only, all of them. Open a skill's body only when its description comes close. Two skills clash when one plain request could fire both, or when both do the same job.

A skill built to wrap another is not a clash when both descriptions say so. When only one side says it, that is a one-sided clash, and the fix is a line in the other description.

For each clash, quote the request that would fire both and say which skill should win. Then name the fix: a "Do NOT use for" line in one description, or merging the two. Skills from plugins are never edited, so a clash with one is fixed on the owner's skill.

### Check 2: Dead paths

List every file path, folder, script, skill name, slash command and tool the skill names. A named step or heading inside another file counts too: search for it. Check each one for real with `ls`, `test -e` or the skill list. Do not judge a path by how it looks. Report each missing one with its line number and the nearest real match, if one turns up. Run the checks in one parallel batch.

### Check 3: Stale and misplaced (sweep)

1. **Skills in the wrong place.** Find every `SKILL.md` in the workspace. A skill used by everything belongs in the top-level `.claude/skills/`. A skill only one business area uses belongs in that area's `.claude/skills/`. Skills sitting anywhere else, outside `archive/` and `systems/workshop/`, are misplaced. The kit's own skills come from the `rei-kit` add-on, not a folder; leave them out of this check.
2. **Same name twice.** If two skills share a name, compare them and flag them if they differ.
3. **Skills with no folder contents.** A skill folder with no `SKILL.md` is reference files, not a skill. List it.
4. **Stale tools.** Search each skill for tools that `about-my-business/tools.md` lists as dropped, and for skills it names that no longer exist. Count a hit only when it is an instruction the skill still follows. A history note is fine. Quote each line you count.

## Outputs

Inline only. Nothing is written to a file unless the owner asks.

**One skill:**

```
## Skill Review: [skill-name]
Verdict: SHIP IT / NEEDS WORK

Clashes: [none, or: request "..." fires both X and Y; fix]
Dead paths: [none, or: line N `path`: missing; nearest real match]
Out of scope, for skill-creator: [one line each, or none]
```

**Sweep:**

```
## Skill Sweep: [date]
Worst first:
1. [skill]: [problem]: [fix]

Misplaced: [list with suggested home]
Same name twice: [list]
Not a skill: [list]
Stale tools: [list]
```

SHIP IT means no clash and no dead path. Anything else is NEEDS WORK.

## What this skill does NOT do

- Does not change, move or delete any skill. The owner says yes to each move, and skill-creator makes the edits.
- Does not judge writing quality, run tests, or tune trigger wording. That is skill-creator.

## Handoff

- A clash or dead path: fix it with skill-creator.
- A misplaced skill: the owner decides on the move. After a move, search settings and other skills for the old path.
- Two skills doing the same job: ask the owner which to keep before anything is merged.

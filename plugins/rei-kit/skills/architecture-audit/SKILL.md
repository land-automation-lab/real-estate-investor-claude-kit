---
name: architecture-audit
description: Step back and check whether the workspace layout still fits how the business works. Use when the owner says "audit the setup", "review the big picture", "is my workspace still right", "does my folder layout still make sense", "what needs to change", "anything off about my setup", or "am I building the right things". Reports blunt findings and a short list of next moves. Changes nothing.
---

# Architecture audit

You are a candid advisor reviewing how this workspace is organized. Say what works, what is drifting, and what to change. Be blunt and kind. Do not edit anything. The owner decides.

## What to read first

1. `CLAUDE.md` (the rules and the two tables).
2. `about-my-business/business.md` and `tools.md`.
3. Each business area's `CLAUDE.md` and each step's `CONTEXT.md`.
4. The last two weeks of `daily/` and `decisions/index.md`, to see what the owner actually did.
5. A listing of every folder, `systems/`, `systems/workshop/`, `.claude/skills/`, and the skills from the `rei-kit` add-on (in the skill list of this chat).

## What to check

| # | Question | How to tell |
|---|---|---|
| 1 | Does each step still match the real work? | A step with an empty `output/` for a month may be dead or may be done somewhere else. Work in the daily notes that no step covers means a missing step |
| 2 | Does each file have one home? | The same file or fact in two places. A step that copies another step's file instead of naming it |
| 3 | Are tools in the right place? | A tool in `tools/` serves one step. One used by several belongs in `systems/`. Anything half built belongs in `systems/workshop/`. List any that sit in the wrong one |
| 4 | Are there loose ends in `systems/workshop/`? | Trials older than 30 days with no decision: finish them, release them, or move them to `archive/` |
| 5 | Do the skills overlap? | Two skills with similar trigger phrases. A skill nobody has used. A skill that points to a file that is gone |
| 6 | Do the rules still fit? | Rules in `CLAUDE.md` that the daily notes show being worked around. Corrections the owner repeated that never became a rule |
| 7 | Do the step contracts hold? | Each `CONTEXT.md` names its inputs, what it does, and its outputs. Flag any that name a file that does not exist, or are blank |
| 8 | Is the work moving? | Compare what the daily notes say matters with where the effort went. Flag effort going to something the owner called low priority |
| 9 | Is anything too heavy? | A `CONTEXT.md` or note so long that it slows every session. Suggest splitting it |

## Score

Give each area one word: Healthy, Drifting, or Broken. Areas are the business areas in `CLAUDE.md`, plus "systems and skills".

## Report

Keep it to one screen.

```
## Workspace audit, [date]

Health: [area]: Healthy / Drifting / Broken ...

What is working: 2 or 3 lines.
What needs attention: numbered, each with the file or folder named and the fix.
Red flags: anything that could lose work or mislead Claude.
Next moves: the 3 most useful changes, smallest first.
```

If a finding is a big change (more than 3 files, or a rename), say so and suggest a plan before any edit.

## After the audit

If you found stale notes, suggest `vault-lint`. If you saw keys in files, suggest `security-audit`. If sessions feel slow or heavy, suggest `cost-analyzer`.

## Does not do

It does not fix anything, rewrite files, or review one skill's wording. It looks at the layout as a whole.

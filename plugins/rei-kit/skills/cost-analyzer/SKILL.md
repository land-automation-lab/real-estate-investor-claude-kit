---
name: cost-analyzer
description: Find what is eating context and usage in this workspace, and what could be cheaper. Use when the owner says "cost check", "how much is this costing me", "what is eating my usage", "are my skills heavy", "why is Claude slow or hitting limits", "optimize usage", or "efficiency audit". Measures how much every skill, rule file and note loads at the start, flags the heavy ones, and recommends cuts. Reads only, changes nothing.
---

# Cost analyzer

On a normal subscription the cost is not dollars per call. It is how fast the owner reaches the usage limit, and how much room is left in each chat. Both depend on how much text gets loaded. This finds the heavy parts.

Never suggest a pay-per-use key. If the owner mentions one, say the kit runs on the normal subscription and ask what they are trying to do instead.

## Steps

1. **Measure what loads every time.** Estimate size as characters divided by 4 (a rough count of tokens). Measure:
   - `CLAUDE.md` and any file it pulls in with an `@` line, plus the memory index
   - each skill's description line (all of them load every session)
   - the area `CLAUDE.md` and step `CONTEXT.md` for the area the owner works in most
2. **Measure what loads on demand.** For each skill, the full `SKILL.md` plus any reference files it names. Make a table sorted heaviest first:

| Skill or file | Characters | Rough tokens | Loaded when |
|---|---|---|---|

   Flag anything over 5,000 tokens that loads often, and any file whose content appears twice.
3. **Look for waste.**
   - A long file read in full when only one section is needed. Suggest splitting it.
   - Skills with overlapping jobs, each carrying the same instructions.
   - Big files in `output/` or `inbox.md` read each session. Suggest moving old items to `archive/`.
   - Long loops where Claude reads many files one by one. Suggest handing the reading to a helper so the main chat stays light.
   - Always-on notes that only matter for one task. Suggest moving them to that step's `CONTEXT.md`.
4. **Ask two questions** if the owner has not said: which task do you run most, and when do you hit the limit? Use the answers to rank the findings.
5. **Check the real numbers if available.** Claude Code's `/usage` and `/context` commands show actual use and what fills the current chat. Ask the owner to run them and paste what they see, or run them yourself if you can. Do not guess figures you did not measure; label estimates as estimates.

## Report

```
## Cost analysis, [date]

Always loaded: about N tokens (rules, N skill descriptions, memory index)
Heaviest 5: table
Waste found: bullets, each with the file
Top 3 fixes: action, what it saves, effort (small / medium / large)
```

Quick wins first: no downside, a few minutes. Then medium: needs a rewrite of a skill. Then bigger changes.

## Follow-ups

If a skill is heavy for its job, suggest trimming it. If notes are stale or doubled, suggest `vault-lint`. If the layout is the cause, suggest `architecture-audit`.

## Does not do

It does not edit skills or move files. It recommends, and the owner says yes to each change.

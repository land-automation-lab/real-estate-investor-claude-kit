---
name: context-refresh
description: Bring the business profile and tools list up to date after things changed. Use when the owner says "update my context", "refresh my docs", "things have changed", "what changed in my tools", or mentions a tool added or dropped, a new connection, or a changed way of working. Also use quietly when such a change comes up in conversation. Reads recent notes, proposes small edits, shows them first, and changes only what moved.
---

# Context refresh

Two files drift fast: `about-my-business/tools.md` (what tools the owner uses) and `about-my-business/business.md` (what the business is doing now). This keeps them true with small edits. It is not an audit of everything.

## Files it may change

| File | What can change |
|---|---|
| `about-my-business/tools.md` | A tool added, dropped or replaced. A connection made or broken. A gap now filled |
| `about-my-business/business.md` | Only the parts about current work, goals or active projects, and only if recent notes show a change |

It never touches `CLAUDE.md`, `rules/operating-rules.md` or any step's `CONTEXT.md`. If one of those needs a change, say so and let the owner decide.

## Steps

1. **Read both files.** Note any "last updated" line at the bottom. If there is none, treat the file's last edit date as the starting point.
2. **Read what happened since then.** Look at, newest first: the notes in `daily/`, `decisions/index.md` and any decision notes added since, and `inbox.md`. Look for: a tool added, dropped or replaced; a tool connected to another; a new automation or skill; a project started, finished or stopped; a goal that changed.
3. **If nothing relevant turned up**, say "Both files are current, nothing to change." Stop. Do not pad.
4. **Draft the edits.** List each one by file, in plain words: "tools.md: mark the new scheduling tool as in use, remove the old one."
5. **Ask only about real doubts.** If a note is unclear (did the tool get set up, or only tried?), ask the owner with two or three choices. Never ask about goals in general, and never ask "what changed?" open-ended.
6. **Show the edits and wait for a yes.** Then make them, changing only the lines that moved. Never rewrite a file from scratch. Never delete content without a yes: mark it "possibly out of date" instead.
7. **Stamp the files.** Put `Last updated: YYYY-MM-DD` at the bottom of each changed file.
8. **Check they agree.** A tool must not be "in use" in one file and "dropped" in the other.
9. **Report in two lines.** Which files changed, and the one key change.

## After the refresh

If several files look more than 14 days old, suggest running `vault-lint`. If a tool change affects how the folders are used, suggest `architecture-audit`.

## Rules

- Notes the owner wrote are the source. Do not guess what changed.
- Show edits before making them.
- Keep it fast. Under three minutes of the owner's time, often zero.

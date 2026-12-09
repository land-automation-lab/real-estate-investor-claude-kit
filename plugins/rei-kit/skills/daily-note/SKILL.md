---
name: daily-note
description: Write or add to today's log of what actually got done. Use when the owner says "log today", "write the daily note", "create today's daily note", "start today's note", "new daily note", "end of day", or when a working session has finished its work. If work is still unfinished and they are moving to a new chat, that is handoff, not this.
---

# Daily note

One file per day in `daily/`, named `YYYY-MM-DD.md`. It records what was done, not what was suggested. A new chat reads the newest one to know where things stand.

## Hard rules

1. Find today's date from the system. Do not guess it.
2. If today's note exists, add to the bottom of it. Never overwrite or rewrite earlier entries.
3. Log only what actually happened in this chat. Nothing you proposed that was not done.
4. No keys, passwords, or private details about real people. Refer to "a customer" or "a lead", not a name.
5. Keep it short. A day's note should fit on one screen.

## What each entry has

```
## HH:MM  short title of what this session was about

**Done**
- what was finished, one line each, with the file or place it landed

**Decided**
- choices the owner made (also record big ones with record-decision)

**Still open**
- what is not finished and what the next step is

**Learned**
- anything that became a rule today (one line, and say it was saved with make-this-a-rule)
```

Leave out any section that has nothing in it.

## Steps

0. If they only asked to start or create today's note and there is nothing to log yet, create `daily/<today>.md` with the heading `# YYYY-MM-DD` and stop. If it exists already, say so. Never overwrite it, and never create a note for another date.
1. Check whether `daily/<today>.md` exists.
2. Build the entry from this chat only.
3. Create the file or append the entry.
4. Tell the owner in one line that it is saved, and read back the "Still open" items.

## Not this skill's job

Summaries of plans. Briefings. To-do lists (those live in `inbox.md`).

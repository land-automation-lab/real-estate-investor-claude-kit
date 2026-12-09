---
name: handoff
description: >-
  Write a handoff so a fresh chat can pick up an unfinished task. Use only when work is NOT finished and will continue in a new chat: the owner says "give me a handoff", "write me a handoff for...", "handoff prompt", "I'm starting a new chat", "this chat is getting long", or asks for a separate new job in a chat that has already done a big build. Not for the end-of-day log of finished work (that is daily-note).
---

# Handoff

A long chat gets slow and starts forgetting. The fix is to start a new one, with a short note that tells it exactly where things stand.

## Hard rules

1. Write for a reader who has seen nothing in this chat. No "as discussed".
2. Separate what was checked from what is assumed. Label guesses as guesses.
3. Carry over every limit the owner set ("don't change X", "counts only", "read only").
4. No keys, passwords, or private details about real people.
5. Under 60 lines in the file. The paste-in block (see Steps) is 150 words or fewer.
6. Quote the owner's own words for the job and for every limit. Never reword a limit. A dropped limit is the costliest mistake a handoff can make.
7. Do not copy a number that can go stale (a count, a price, a total). Point to the file that holds it.
8. Anything not checked in this chat goes under "Assumed, not checked", with what was seen.

## What it contains

```
# Handoff: <task name>  (<date>)

## What we're doing and why
Two or three sentences in the owner's terms.

## Read these first, in this order
1. path - why
2. path - why

## Where things stand
- Finished: ...
- In progress: ... (exactly where it stopped)
- Not started: ...

## Decisions already made (don't reopen)
- ...

## Limits the owner set
- ...

## Checked vs assumed
- Checked: ...
- Assumed, not checked: ...

## Ruled out
- what was tried or rejected, and why

## Next step
One concrete action.
```

Leave out any heading with nothing under it. Never write "None".

## Steps

1. Write the handoff to `HANDOFF.md` inside the task's own folder (the step folder it belongs to, or its `systems/` folder). If the task has no folder, use `daily/handoff-<date>-<short-name>.md`.
2. Also add a "Still open" line to today's daily note pointing at the file.
3. Reply with a short paste-in block in one code block, 150 words or fewer, that stands on its own: the job in the owner's words, what done looks like, the path to the file, and the Decided, Ruled out, Not verified and In the way lines when there is something real to say. The new chat should not need to open the file just to know what the job is. Under it, write `Saved: <path>`.
4. A separate new job asked for in a long chat that has already built something: do not start it here. Say it is a separate job, give the block, and add: `Say "do it here" and I'll build it in this chat.` If they say that, build it here and do not raise a fresh chat again.
5. Small one-step requests that a skill already covers stay in this chat. A handoff is for a separate job with several steps.
6. When a new chat picks the job up, move the handoff file into a `done/` folder beside it. Never delete it.

## Not this skill's job

Continuing the work. Summarizing a finished task (use daily-note).

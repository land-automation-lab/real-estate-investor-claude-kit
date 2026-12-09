---
name: vault-lint
description: A short interview to refresh stale workspace notes and catch things filed nowhere. Use when the owner says "vault lint", "lint my workspace", "context check", "are my docs stale", "refresh my notes", or when you notice notes in about-my-business/ or the step CONTEXT.md files are more than 14 days old. Also use at the end of a long session that changed how the business runs. Takes about 10 minutes.
---

# Vault lint

Finds stale notes, facts that were written down in the wrong place, and notes that contradict each other. Then fixes them with a few yes or no questions. The owner's time is the limit, so be quick.

## Phase 1: Scan silently

Do not say anything until the scan is done.

1. **Freshness.** Read `about-my-business/business.md`, `about-my-business/tools.md`, and each step's `CONTEXT.md`. Find the "last updated" line or use the file's last edit date. Flag anything 14 or more days old. Rank: `business.md` and `rules/operating-rules.md` matter most, step `CONTEXT.md` files next, the rest last.
2. **Facts filed nowhere.** Read the last five notes in `daily/` and the open lines in `inbox.md`. Look for facts that belong in a file but are not there yet: a tool change (goes to `tools.md`), a changed goal or project (goes to `business.md`), a step that now works differently (goes to that step's `CONTEXT.md`), a choice that was made (goes to `decisions/`).
3. **Inbox backlog.** Count lines in `inbox.md` older than 3 days that are still not handled.
4. **Memory conflicts.** If a `memory/MEMORY.md` exists, scan its lines for two that contradict each other, or one that names a tool or file that is gone. Do not open every note.
5. **Broken pointers.** In the files above, find mentions of a file or folder path. Check each exists. Rank: broken in `business.md`, `tools.md` or a file edited in the last 14 days is high; in an old daily note it is low (list it, do not ask). If git history shows the target was renamed and the new name is clear, fix it without asking.

## Phase 2: Ask

Open with one line: "Checked N notes, found M things."

Then ask at most 5 questions, most important first. Each one names a file, is yes/no or multiple choice, and can be answered in a word.

```
1. tools.md was last updated 22 days ago. Has your tool setup changed?
   a) Still accurate
   b) Something changed: tell me what
```

If the notes show no change in that area, make "still accurate" the first choice. Do not ask about anything you can check yourself: if a daily note says a project is dead and business.md still lists it, just propose the edit.

If nothing is wrong, say: "All clear. Notes are fresh, nothing misfiled, inbox is clean. Nothing to update."

## Phase 3: Apply

After the owner answers, make all the edits at once. A note confirmed "still accurate" gets only its date refreshed. Report changes in a small table: file, what changed. If something is still stale because the owner chose to leave it, mention it once and do not nag.

## Rules

- Never invent an answer to your own question.
- Never more than 5 questions.
- Never delete a fact without a yes.
- Whole process under 10 minutes.

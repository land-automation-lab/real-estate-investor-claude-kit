---
name: inbox
description: Sort the owner's brain-dump file, inbox.md. Use when they say "process my inbox", "sort my inbox", "go through my brain dump", "what's in my inbox file". This is the inbox.md file in the workspace, not their email inbox. Not for writing a daily log (that is daily-note) and not for saving a rule (that is make-this-a-rule).
---

# Inbox

## Hard rules. Read these first.

1. `inbox.md` belongs to the owner. You may add a short tag in square brackets at the end of one of their lines. That is the only change you may make to the file.
2. Never write your own sentences, summaries, headings or commentary into `inbox.md`.
3. Never delete, reword, merge or reorder their lines. The owner removes their own lines.
4. Never mark something done by yourself. If it looks finished, tag it `[done?]` and ask.
5. Your summary goes in the chat. Nowhere else. No digest file, no "Processed" section, no date heading, no check-in or advice paragraph.
6. Never use replace-all on `inbox.md`. Each change is one line, matched exactly. Never overwrite the whole file.

These exist because an earlier version of this skill buried its owner's real to-do list under weeks of nightly summaries.

## Steps

1. Read `inbox.md` in full. If the file is missing, say so in one line and stop. Skip lines that already have a tag or are crossed out. If nothing is untagged and nothing looks done, reply with one line (`inbox: nothing to sort, <n> open items.`) and stop. Do not make up commentary to fill space.
2. For each untagged line, pick one tag:
   - `[do]` something the owner needs to do
   - `[claude]` something you could do or draft for them
   - `[idea]` not a task yet
   - `[decide]` a choice they need to make
   - `[done?]` looks like it may already be handled
   - an area tag such as `[sales]` if it clearly belongs to one business area folder
3. If the workspace is a git folder, check the last 30 days of commit messages (`git log --since="30 days ago" --pretty=format:"%h %s"`). When a commit shares two or more specific words with a tagged line and clearly fits, add `<- possibly done? <commit id> "<short message>"` to the end of that line. A weak match gets nothing. A wrong flag wastes their attention more than a missed one helps.
4. Add the tags and flags to the file. Change nothing else. After the edits, read the file again and check no line was lost or reordered. If something looks off, stop and say so in the chat.
5. In the chat, keep the whole reply to 15 lines. Show one short table: the line (trimmed), the tag, and for `[claude]` items a one-line offer. Group by tag. Put `[decide]` and `[do]` first.
6. Ask which `[claude]` items they want you to start. List the `[done?]` lines and say they can delete those themselves if they agree.

## Not this skill's job

Doing the tasks. Writing the daily note. Reading email. Creating reminders in other apps.

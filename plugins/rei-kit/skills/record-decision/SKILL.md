---
name: record-decision
description: >-
  Record a decision so future chats stop reopening it. Use for a tool or an approach: the owner picks one over another, drops something they tried, or says "record this decision", "we're not using X anymore", "stop suggesting X". Not for a preference about how to work (that is make-this-a-rule).
---

# Record a decision

Without this, a new chat will cheerfully suggest the tool that was tried and dropped last month.

## Hard rules

1. Write what was decided and why in the owner's terms. No selling, no hedging.
2. Every dropped option gets a "don't suggest again" line that says what would have to change for it to be worth another look.
3. If this reverses an earlier decision, say so at the top and name the earlier one.
4. No keys, no prices that are private, no private details about real people.

## The note

Save as `decisions/YYYY-MM-DD-short-name.md`:

```
# <What was decided>

Date: YYYY-MM-DD

## Decision
One or two sentences.

## What was tried or considered
- option - what happened

## Why
The real reason, plainly.

## Don't suggest again
- <the dropped thing>, unless <what would have to change>

## Applies to
Which part of the business or which builds.
```

## Steps

1. Say the decision back in one sentence and get a yes.
2. Write the note.
3. Add one row at the top of the table in `decisions/index.md`: date, the decision with a link to the note, and the "don't suggest again" line.
4. Tell the owner in one line that it is recorded.

## Using the log

Before recommending any tool or approach, read `decisions/index.md`. If what you were about to suggest is on the "don't suggest again" list, don't, unless the stated condition has changed. If you think it has, say exactly what changed.

## Not this skill's job

Recording small choices inside one task. Recording preferences (use make-this-a-rule).

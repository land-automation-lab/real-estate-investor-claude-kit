---
name: meta-rule
description: "\"what's the meta rule here\", \"what's the lesson in this\", \"what did we learn from that change\", \"add that to the meta rules\". Use right after a rule, guard, skill or setting was added or changed because something went wrong: name the general principle behind the change and save it to a short list the owner can reuse. Also use when the owner asks what the bigger lesson is. Do NOT use for saving the rule itself (make-this-a-rule) or for recording a choice between tools (record-decision)."
---

# Meta rule

Each time the owner changes how Claude is set up, there is a specific fix and, often, a principle behind it that applies to any setup. The fix helps once. The principle helps every time. This skill writes the principle down, with the real case next to it, in one list.

"The invoice folder now has its own rules file" helps nobody else. "When a rule only matters in one place, put it in that place" helps anyone.

## Inputs

- The change that was just made and what went wrong before it. Use the chat itself, or the rule note or decision the owner points to. Read the actual words, not a summary.
- `rules/meta-rules.md`: the list. Read all of it before writing, because the principle may already be there. If the file does not exist, create it on first use with the heading `# Meta rules` and one line saying what it is.

## Process

1. **Find what actually went wrong.** Ask why the setup let it happen: what was missing, in the wrong place, or pulling against something else. If a first fix failed and a second one worked, say so in the case, because a fix that failed first teaches more. If the cause is not known, claim only what the change shows.
2. **Say the principle in one plain sentence.** It passes when all four hold:
   - It names no tool, company, file or person. Someone with a different business could use it tomorrow.
   - It says what to do, or what a sign means. Not a topic ("guards matter").
   - It is about how to set up or work with an AI assistant, not about the owner's customers or deals.
   - The case really shows it. Do not stretch a small fix into a big claim.

   Keep it under about 20 words.
3. **Decide whether there is one at all.** Many changes have none: a typo, a moved file, a one-off preference. Then write nothing and say so in one line. If you are unsure, leave it off the list and call it borderline in the reply so the owner decides. A short list is easier to use than a padded one.
4. **Check the list for the same principle.** Same idea in different words counts as the same. If it is there, add this case under it. A principle with three cases is the strongest kind.
5. **Write it to the list** (format below), newest principle at the top.
6. **Tell the owner in two lines or less:** the sentence, and whether it is new or another case of an old one. Then carry on with what was under way.

## Output: one entry in `rules/meta-rules.md`

```
## <The principle, one plain sentence>

- **Use it when:** <the situation where you would reach for this, one line>
- **The case (<date>):** <what happened, what the setup was missing, what changed. Three or four lines, told so a stranger follows it.>
```

Another case of a principle already on the list: add one more `- **The case (<date>):**` line under the existing heading.

## What this skill does NOT do

- Does not save or change a rule or a memory note. That is `make-this-a-rule`.
- Does not choose between tools or approaches. That is `record-decision`.
- This list is for the owner to read and reuse. Nothing loads it automatically into a chat.

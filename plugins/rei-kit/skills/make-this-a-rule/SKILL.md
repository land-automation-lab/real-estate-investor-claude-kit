---
name: make-this-a-rule
description: >-
  Turn a correction into a saved rule so it sticks in future chats. Use for a way of working: the owner says "make this a rule", "remember this", "don't do that again", "always do X", "never do Y", or corrects the same thing a second time. Not for choosing or dropping a tool or approach (that is record-decision).
---

# Make this a rule

Fixing something once in a chat helps for one chat. Saving it as a rule fixes it for good. This is the habit that makes the workspace get better over time.

## Hard rules

1. One rule per note.
2. Every note has a **Why** with what actually happened, and a **How to apply** with when it does and doesn't apply. A rule with no reason gets applied too literally.
3. Use the owner's own words for what went wrong when you can.
4. The rule line restates only what the owner said. Anything you add (scope, exceptions, numbers, how to do it) goes under "How to apply" and is marked as your reading. If they could read a sentence and say "I never said that", it belongs there.
5. Never guess why Claude made the mistake. If you cannot point to the line in this chat that shows the cause, write "not known" in the note.
6. Check for an existing note that covers it first. Update that one. Do not add a second.
7. No keys, no private details about real people.

## Steps

1. Check whether it is already a rule. Search the memory notes, `rules/operating-rules.md` and the area `CLAUDE.md` files for the subject. If it is, go to "When the same rule keeps getting broken". A second copy is how rules drift.
1b. Answer four questions to yourself, one line each: Is it a good rule? Should it be a guard that blocks instead of a note? Is another rule already meant to do this job? Does it contradict a rule they already have? If an answer points elsewhere (a guard, fixing the old rule's wording, no rule), say so and do that instead.
1c. Say the rule back in one sentence and ask "Is that the rule?" Fix it until they say yes. If they only described or corrected a behavior and did not use rule words, ask "Make that a standing rule?" first.
2. If you do not know when it should NOT apply, ask one question about that.
3. Decide where it belongs:

   | Kind of rule | Where it goes |
   |---|---|
   | How the owner likes things done, a preference, a correction | A memory note (see below) |
   | Applies to every single task and is one line | Propose adding it after the numbered rules in `CLAUDE.md`. Only if that file stays under 80 lines |
   | About building, tools, installing, deleting, scheduling | `rules/operating-rules.md` |
   | About one business area only | That area's own `CLAUDE.md` |
   | About one step only | That step's `CONTEXT.md` |
   | About how a skill behaves | That skill's file |

   Most rules are memory notes. When unsure, use a memory note.

4. Write it. A memory note looks like this:

   ```
   ---
   name: short-name-with-hyphens
   description: one line that would help you decide later whether this note matters
   type: feedback
   ---

   The rule, in one or two sentences.

   **Why:** <date>. What happened, in their words if possible.

   **How to apply:** When it applies. When it does not.
   ```

   Save it in your memory folder and add one line to the memory index. If your own instructions describe a different format for memory notes, follow theirs and keep the Why and How to apply lines. If this workspace keeps memory in a `memory/` folder, save it there.

5. Tell the owner in one line what was saved and where.

## When the same rule keeps getting broken

If a note for this already exists and the mistake happened anyway, say so and do not add a copy. Add one dated line with their words to the old note, right under the rule. If the wording was unclear the first time, reword that one line and keep it short. If it was already clear, or this is the second skip, offer the stronger fix: "This rule is written down and still got missed. Want me to turn it into a guard that blocks it instead?" Words that depend on being remembered get forgotten. If they are narrowing or dropping a rule, put the new wording at the top of the note and the old wording under a "History" heading.

## Not this skill's job

Saving facts about one task or one deal. Saving things that only matter today.

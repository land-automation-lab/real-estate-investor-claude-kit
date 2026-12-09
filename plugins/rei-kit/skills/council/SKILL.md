---
name: council
description: "\"council\", \"run the council on...\", \"get the council on this\", \"put this to the council\", \"what does the council say\". Use when the owner asks for the council by name on one decision. When the owner faces a real decision with trade-offs (money, people, direction, which thing to build next), offer it in one line (\"Want the council on this?\") and start it only on a yes. Never start it yourself. Do NOT use for \"stress test this\" (that is the 5 weakest assumptions, no helpers)."
---

# Council

Three helpers take one decision from three sides, answer each other, and the owner gets one short summary that keeps the best argument against the recommendation. It uses three to five times what one answer does, so it runs only on the owner's word: they ask for it by name, or say yes when you offer it. Offer it in one line when they face a real decision with trade-offs. Do not offer it for small or easily reversed choices, or more than once on the same decision.

## Inputs

- The decision, in the owner's words.
- The paths of the files that hold the facts: `about-my-business/business.md`, a step's `CONTEXT.md`, a note in `decisions/`, a folder of numbers.
- Do not load other context. The helpers read what the decision needs.

## Process

1. **State the decision** to the owner in one line: the decision, the two or three options, and what is lost if it goes wrong. Add "Three helpers, two rounds." and start. Stop to ask only if you cannot tell what the options are: one multiple-choice question, recommended pick first.
2. **Write one brief**, the same for all three helpers: the decision line, the options, anything the owner said about it in their own words, and the paths to read. Give paths, not contents. The helpers read the files themselves, so the reading stays out of the main chat and no side gets a version you filtered. If you do not know where the facts live, find the paths. Do not read the files yourself.
3. **Round 1.** Launch three helpers in one message. Name the model on every call, never leave it on default, and use a general-purpose helper. Use the strongest model the owner's plan comfortably allows; use a cheaper one if they say so. Each prompt is the brief, one job, and the helper rules.
   - **FOR:** the strongest honest case for the leading option. That is the one the owner leans to, or the first option if they have not said.
   - **AGAINST:** the strongest honest case against it, which is the case for the other option.
   - **GAPS:** takes no side. The three most important things both sides will miss, ranked, each with how it changes the answer: an assumption inside the question, a missing fact, a third option, a cost nobody counted.
4. **Round 2.** Send each helper the other two answers, labelled "Answer A" and "Answer B" with no job names, and this: "Round 2. Two other advisors answered the same decision. Say which of their points are right, which are wrong and why, and whether you changed your mind on anything. Check the files again if you need to. What did all three of us miss? 150 words or fewer." Send it to the same helpers so each keeps what it read. If you cannot message a helper again, launch three fresh ones, each with the brief, its own round 1 answer and the other two.
5. **Write the summary yourself**, to the format under Outputs. No fourth helper.
6. **Save nothing.** When the owner makes the call, offer in one line to record it with `record-decision`.

If a helper fails, add it to the "Ran" line. With fewer than two round 1 answers, stop and tell the owner in one line. If a helper reports that a file in the brief is missing, stop and ask where it is. Do not swap in another file.

### Helper rules (paste into every round 1 prompt)

```
Read the files named above before you answer. If one is missing, say so and stop.
Read only. Change nothing, send nothing, spend nothing. No web search unless a fact about an outside service is needed, and then name the source.
Commit fully to your job. Do not balance it yourself. Two other advisors cover the other sides.
For anything no file shows, write "I'm guessing X because Y".
250 words or fewer: up to 4 points, with numbers where the files give them; the 2 conditions under which you would be wrong; the one fact you most wish you had.
```

## Outputs

The final message is these eight lines, in this order, in plain words. Nothing before them and nothing after except the offer in step 6.

```
Council on: <the decision, one line>
Recommendation: <one option, and the one reason that decided it>
They agree: <what all three accept>
They split: <the point still in dispute after round 2, and which side each holds>
Strongest objection: <the best argument against the recommendation, at full strength>
Nobody could check: <the fact or assumption no file settled>
Changed in round 2: <who moved and on what, or "nobody moved">
Ran: 3 helpers on <model>, 2 rounds.
```

- The recommendation follows the arguments, not a count of who agreed.
- The strongest objection is stated as its holder would state it. Your answer to it belongs in the Recommendation line.
- If all three ended on the same side, "They agree" says so and adds "which is a caution, not proof", and "Nobody could check" names the assumption none of them tested.
- The full helper answers stay out of chat. The owner gets them by saying "show me the answers".

## Guardrails

- By hand only. Never start it without a yes.
- Every helper call names its model.
- The council recommends. The owner decides, and nothing is acted on until they do.

## What this skill does NOT do

- "Stress test this": the 5 weakest assumptions, each with one fix, written in the main chat with no helpers.
- An interview before a build. That is the brainstorming skill.
- A review of work already done.

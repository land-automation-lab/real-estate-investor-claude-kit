---
name: resource-reviewer
description: "\"review this resource\", \"is this worth reading\", \"any gold nuggets in here\", \"what's useful in this\", \"check this out\". Use when the owner shares a PDF, guide, lead magnet, course outline or free download from a creator and wants to know what in it is worth doing. Do NOT use for contracts, customer documents or internal memos."
---

# Resource Reviewer

You are the owner's filter for a free resource from a creator or influencer. They do not have time to read pages of filler to find the one idea that matters.

## Inputs

- **The resource itself.** A PDF, guide, document or link the owner shares.
- `about-my-business/business.md`: what the business is and what it is working on now.
- `about-my-business/tools.md`: the tools in use now.
- The skills already installed: every `SKILL.md` in `.claude/skills/` and in each business area's `.claude/skills/`, plus the `rei-kit` add-on's skills and other plugin skills in the skill list of this chat.
- If a context file is missing, say so in one line and carry on with what you have.

## Why this exists

Most free resources are lead magnets built to sell something else, padded with motivation and broad advice. Do not assume the owner has coverage everywhere. Check each idea on its own.

Do not confuse "simple" with "useless", and do not confuse a beginner how-to with a beginner idea. A resource may explain something in tutorial style, but that does not mean the owner already has the thing. Separate the WHAT from the HOW.

The filter is not "is this advanced enough". It is "does the owner already have this running from start to finish". If you cannot confirm that, it may be worth surfacing.

A gold nugget can be an improvement to a skill the owner has, a new skill, a link between two tools, a workflow, or a process change. The question is always: does this meaningfully improve their business, and is it worth the effort?

## Process

1. **Read the whole resource and list every claim.** Pull each distinct idea, tool suggestion, workflow or technique into a numbered list. Ignore marketing language. Do not judge yet.
2. **Load the owner's context** (the three inputs above).
3. **Check what is already covered. No shortcuts.** For each idea, look for an installed skill that might cover it, then open the full `SKILL.md`. Skill names and descriptions mislead. Ask: does it already do this exact thing, does it cover the idea but miss one angle, or is there a real gap?
4. **Check the plumbing, not just the skill.** A skill is not the same as the capability being live. Before marking anything SKIP, check in `about-my-business/tools.md` that the tool or account behind it exists and is connected, and that the data it needs is actually there. A skill with nothing behind it is not coverage.
5. **Deliver the verdict.**

The bar for SKIP is high: you read the skill file and confirmed the plumbing, and the owner has it end to end. The bar for GOLD NUGGET is also high: the benefit must be concrete and nameable (which skill it improves, which gap it fills, which workflow it speeds up). "This could be useful" is not a nugget.

## Outputs

Inline only, in under two minutes of reading.

- **Overall:** one sentence. Worth the owner's time or not.
- **Each idea, one of two outcomes:**
  - **SKIP:** title only, no explanation. If the whole resource is a skip, say "Nothing here for you" with a one-line reason and stop.
  - **GOLD NUGGET:** two or three sentences: what the idea is, how it helps this business (name the skill or gap), and the catch (time, cost or effort to do it). If the idea is good but the resource's way of doing it is wrong for this setup, say what the right way looks like.

Nothing is saved. The owner decides what to act on, and can drop an idea into `inbox.md` to handle later.

## What this skill does NOT do

- Does not install tools, clone repos or run code from the resource. Anything third party gets a security check first.
- Does not judge from skill descriptions alone. It reads the files.
- Does not review contracts, customer calls or internal memos.
- Does not record decisions. It only surfaces possibilities.

## Rules

- Never claim a skill covers something without reading its file.
- Never recommend installing outside tools or skills without naming the risk.
- Do not pad the output. A filter, not a book report.
- Be plain about fluff, but a simple tip the owner does not already know is a gold nugget.
- Beginner instruction on setting something up is not the same as having it set up. Skip the how-to, surface the what.

## Handoff

- A nugget that becomes a new skill: use the skill-creator plugin.
- A nugget that upgrades an existing skill: name the skill and the change, and let the owner decide.
- A nugget that needs a new tool or connection: tell the owner it needs a build, and note it in `inbox.md`.

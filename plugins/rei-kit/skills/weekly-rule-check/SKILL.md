---
name: weekly-rule-check
description: Once a week, look back over the week's chats for times Claude skipped one of the owner's standing rules, and propose a fix for each. Use when the owner says "weekly rule check", "rule check", "which rules is Claude skipping", "did that rule stick", "check my rules against this week". Not for checking that files and folders are healthy (that is health-check) and not for saving a new rule (that is make-this-a-rule).
---

# Weekly rule check

You write rules down so Claude stops repeating a mistake. Sometimes it repeats it anyway. This check finds those times, by hand, once a week. It proposes. It never changes a rule, a setting or a skill by itself.

## Hard rules

1. Read only. Change nothing in the chats, the rules or the memory notes during the check.
2. A skip counts only if you can quote the rule and quote what Claude did, from the same chat.
3. Say what you read and what you did not. Never claim "no skips" about chats you did not read.
4. No keys, passwords or private details about real people in the note. Say "a customer", not a name.
5. Never apply a fix without the owner's yes.

## Steps

1. **Pick the window.** Look in `rules/` for the newest file named `rule-check-YYYY-MM-DD.md`. The window starts on that date. If there is none, use the last 7 days.
2. **Collect the rules.** Read these and make one short list, each rule in a few words:
   - the numbered rules in the top-level `CLAUDE.md`
   - the notes in your memory folder (or `memory/` if the workspace keeps them there)
   - `rules/operating-rules.md`
3. **Find the chats.** Claude Code keeps each chat as a file under `~/.claude/projects/`, in the folder for this workspace. List the files changed inside the window. If you cannot see that folder, stop the check there and say: "I could not read your chats, so I cannot check for skips." The notes in `daily/` hold no quotes from chats, so they cannot show a skip. Offer one thing instead: the owner can name a time Claude skipped a rule, and you check the rules list for what to fix.
4. **Flag possible skips.** For each chat, newest first, up to 10 chats (name any you left out): read it and look for these.
   - The owner corrects, repeats or sounds annoyed ("no", "I told you", "again", "stop", "don't").
   - Claude says "done" or "fixed" with no sign it looked at the result.
   - Claude changes several things for one problem, or fixes before reading the error.
   - Claude hands the owner a command to run that it could have run.
   - Claude spends money, sends something or deletes without showing the count and getting a yes.
   - A long reply where a short one was asked for.
   - A file saved somewhere the folder map does not allow.

   For each one, write the rule it may have broken, the owner's words or Claude's words (short quote), and the chat date.
5. **Check every flag.** Go back to each flag and read the turns before and after it. Many flags are false alarms: the owner had already said yes, or the rule did not apply. Keep only the ones where the rule clearly applied and was skipped. If you cannot tell, mark it "cannot tell". If you can start helpers and can choose a stronger model, have the stronger one do this step.
6. **Write the note.** Save it as `rules/rule-check-YYYY-MM-DD.md`, one page:

```
# Rule check, <window start> to <today>

Short version: <N> real skips in <n> chats. <one line on the biggest pattern>.

## Real skips
| Rule | What happened (short quote) | Did the owner catch it? | Proposed fix |

## Compared with the last check
| Rule | This check | Last check | Trend |

## Notes that may be out of date (proposals only)
Up to 10 memory notes or rules that point at something that no longer exists, say they are dead, or disagree with another. Quote the line. Change nothing.

## Not read
Chats left out, and any flag marked "cannot tell".

## Flags that were false alarms
A count only.
```

7. **Propose fixes.** For each real skip, fix the source, not the symptom:
   - Wording unclear: propose clearer wording, then use `make-this-a-rule`.
   - No rule existed: propose one, then use `make-this-a-rule`.
   - A rule was skipped in two weekly checks in a row: words are not enough. Offer to turn it into a guard that blocks it.
   - A rule with no skips for four checks in a row can be proposed for removal from the list, to keep the check small.
   - A rule keeps producing false alarms: it is written wider than the owner means. Propose narrower wording.
8. **Tell the owner,** eight lines or fewer: how many real skips, how many they had not caught, the top two patterns with the proposed fix, and one question: "Which of these fixes should I apply?" Link the note. Do not paste it.

## Not this skill's job

Applying fixes without a yes. Reviewing code. Checking folders and files (health-check).

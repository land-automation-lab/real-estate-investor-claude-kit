---
name: security-audit
description: Check the workspace for leaked keys and personal data that should never be there. Use when the owner says "security audit", "check my security", "are my keys safe", "am I leaking anything", "data privacy check", "is my social security number in here", "what am I sharing with Claude", or "anything sketchy about my setup". Scans files, saved history and connected accounts, then gives a short risk list with fixes. Reads only, changes nothing.
---

# Security audit

Find every place a password, key or private number could leak, then tell the owner exactly what to fix in plain words.

## The one hard rule

Never print a real key, password or number in the report. Name the file and line, show only the first 4 characters and write "(hidden)". A report that repeats a secret defeats its own purpose.

## What the owner never wants in the workspace

Ask the owner once, at the start, to confirm this list, and add anything they name:

| Data | In the workspace |
|---|---|
| Social security number | Never |
| Tax returns, W-2s | Never |
| Bank account or routing numbers | Never |
| Passwords and API keys | Never in a file. Use a password manager |
| Business deal values, customer names, prices | Fine for business work |

Every audit answers one question: could one of the "never" items get into a file Claude can read?

## Checks

Run them in order. They only read.

1. **Keys in files.** Search the whole workspace (skip `.git/` and any `node_modules/`) for lines where the word key, secret, token, password or bearer is followed by a long unbroken value of 20 or more letters and numbers. Search for long strings starting `eyJ`, `sk-`, `ghp_`. For each hit: file, line, and whether the file is ignored by git.
2. **Env files.** List every `.env` and `.env.*` file. Are they in `.gitignore`? Who can read them? Only the owner should be able to read them.
3. **Keys in saved history.** If the workspace is a git folder, check whether an `.env` file was ever added, and whether any past change contained a key pattern from step 1. A key that was ever saved in history counts as leaked even if the file is gone now.
4. **Private numbers.** Search text, CSV, markdown and JSON files for the shape of a social security number (3 digits, 2 digits, 4 digits, with dashes or spaces) and for 9 to 17 digit runs near the words account, routing or bank. Expect false alarms (phone numbers, ids); read the context before flagging. Any real one is critical: give the file path so the owner can move or delete it right away.
5. **Connected accounts.** Read `.claude/settings.json` and any `.mcp.json` or settings file the workspace has. List every connected service (email, drive, calendar, anything else). For each, ask: what can it read, and what could it do if its login leaked? Email and drive reach everything by default. Recommend narrowing: a "business only" label in email, a business-only folder in drive.
6. **Settings guards.** Confirm `.claude/settings.json` still has its `deny` and `ask` lists and that the stray-file guard is on. Note anything that was loosened.
7. **Public pages.** If the workspace holds any web page, form or shared link that others can open, note whether it asks for a login. A link that works for anyone who guesses it is a finding.

## Report

One screen, at most 50 lines. Default to this and nothing more.

```
# Security audit, [date]

Overall: SECURE / NEEDS ATTENTION / AT RISK
Scans: keys [N found] | private numbers [clean / N found] | connected accounts [N]

| # | How bad | Finding | Fix | Time |
| 1 | Critical | one line | the exact step | 5 min |

Fix today: the three most urgent, in plain words.
Private numbers: one sentence on whether any could reach Claude.
```

Severity words: Critical (a live key or private number in a file or in history), High (a wide-open connection or public page), Medium, Low.

If the owner asks for detail on one finding, expand only that one.

## Fixing

Do not rotate keys, delete files or change settings by yourself. Say what to do, and offer to help once the owner says yes. For a leaked key, the fix is always: make a new key in that service's own website, put it in the password manager or `.env`, and delete the old one there.

## Follow-ups

Keys found in many places: suggest `cost-analyzer` to see whether every service is still worth keeping. Layout problems: suggest `architecture-audit`.

## Does not do

No active attacking, no changing credentials, no judging how well a skill is written, no cost review.

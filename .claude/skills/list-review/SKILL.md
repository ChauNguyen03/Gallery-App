---
name: list-review
description: Review a BA list (function decomposition, feature list, flow, test cases) from three viewpoints, BA, PM and Developer, and say whether each can easily understand it. Use when the user asks to review, check or validate a list "as BA, PM, developer".
---

# List review (BA · PM · Developer)

Reads one list and answers one question for each role: **can I easily understand and use this?**

## Rules

- Review only. Don't change the file. Suggest changes; the user decides.
- No guessing. Point to the exact row (ID) for every comment.
- Stay in the list's scope. For a function decomposition, rules and values belong to a later analysis phase: list them as "for analysis phase", not as errors.
- Short sentences, full meaning.

## What each role checks

| Role | Checks |
|---|---|
| BA | Clear names (verb + object). Same verb style across rows. No duplicates or overlaps. Units shown where needed. Nothing missing from the feature. |
| PM | Scope matches the feature name. Size is reasonable for one feature or should be split. Easy to prioritise and track. |
| Developer | Each row maps to one setting or action. Input type is clear (%, px, select, toggle). Possible conflicts between rows. |

## Output (in chat)

For each role:

- **Easy to understand?** Yes / Mostly / No
- **Good:** 1–3 bullets
- **Unclear:** bullets with row ID and a suggested fix

End with:
- **Summary:** one line per role.
- **For analysis phase:** questions that are not decomposition issues.

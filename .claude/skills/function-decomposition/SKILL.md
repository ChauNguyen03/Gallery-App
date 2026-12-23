---
name: function-decomposition
description: Break a Gallery App feature (e.g. "Lookbook – Layout settings") into a function decomposition: feature → functions → sub-functions, as an Excel file. Use whenever the user asks for function decomposition, a functional breakdown, or a feature tree for a requirement.
---

# Function decomposition

Read and follow `Gallery App-Sprint 02/decomposition/rules.md` first. It holds the user's feedback rules.

Turns one feature into a list of functions and sub-functions. Nothing else.

## Scope

- Only functions and sub-functions.
- No rules, values, ranges, default values, device behaviour, QA notes or open questions. Those belong to a later analysis phase.

## Rules

- **No guessing.** The user names the functions and sub-functions. Record them exactly as given. Don't invent, rename or regroup them.
- If a function or sub-function is unclear, ask at most 3 questions in one message, each answerable in a few words. Wait for answers.
- When the user gives a change, make it first, then ask about what is missing.

## Output

Excel file, one sheet, saved as `Gallery App-Sprint 02/decomposition/<feature-name>.xlsx` (kebab-case).

- Row 1: title `Function Decomposition — <Editor>: <Feature>`.
- Row 4: header. Columns: **Feature | ID | Function | Sub-ID | Sub-function | Impacted area**.
- One row per sub-function. IDs: F1, F2… and F1.1, F1.2…
- No Description or Area column.

Send the file to the user after each change.

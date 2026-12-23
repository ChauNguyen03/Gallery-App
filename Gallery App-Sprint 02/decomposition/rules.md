# Rules — Function decomposition

Learned from the user's feedback. Follow these every time.

## Scope
- Only functions and sub-functions.
- No values, ranges, defaults, device behaviour or questions. They belong in business rules.

## Names
- Use the user's own words. Don't invent or rename.
- Match the real editor: same labels and same order as the screenshot.
- Add the unit when the editor has one, e.g. "Set corner radius (px, %)".
- A function name must not clash with its sub-function.
- If a sub-function only repeats its function, remove it. The function stays as 1 row.

## IDs
- Keep the original IDs. Renumber only when asked.
- When sub-functions move to another function, give them new IDs under that function (e.g. F4.1, F4.2) and update links in Impacted area.

## File
- One Excel file per feature: `decomposition/<feature>.xlsx`.
- Columns: Feature | ID | Function | Sub-ID | Sub-function | Impacted area.
- No Description or Area column.

## Working
- Make the change first, then ask about anything missing.
- Ask at most 3 short questions. Don't guess.
- Send the file after each change.

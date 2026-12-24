# Rules — Business rules

Learned from the user's feedback. Follow these every time.

## When
- Write rules only after the user finishes the functions and asks.

## Table
- Columns: BR ID | Function | Sub-function | BR Group | Rule | New feature.
- Function column: the function name. Sub-function column: the sub-function name, blank if there is none.
- Order rules exactly as the function table (function, then sub-function order).
- One sub-function per row. Exception: when 2 sub-functions have exactly the same rule, merge them into one row (list both functions and sub-functions).
- One row per BR group for each function, only when the point can't be included in an existing row.
- Each point on its own line in the cell.
- BR Group names have no numbers.
- Each BR Group cell has a note: key question and main checks (from the BR Groups sheet).

## BR Groups
- Data rule, Constraint rule, Process rule, Computation rule, Access rule, System logic rule, Definition, Factor combination.
- A rule for the whole function (not one sub-function) goes first in that function, with Sub-function blank.
- Add a new group only when the user gives one, with its key question and main checks.

## Writing a rule
- Short sentences, full meaning.
- Say "user", not "merchant".
- Data rule: only data type, value, default, total.
- Write "Value:" (not "Allowed values:") to keep it short.
- Dropdown: "Data type: option in dropdown list."
- Use a fixed list when given (e.g. 25%, 50%, 75%), not a range.
- Options that depend on another value: group them in the same rule, no duplicate lines.
  E.g. "List: Numbered, Horizontal, Minimal." / "Row, Slider: Left align, Right align, Center align."
- No repeats across rows. If a rule only repeats another, remove it.
- Within one sub-function, don't break a rule into a new row if it can be included in an existing one.
  E.g. "Mobile: 1 card per row." goes inside the cards-per-row data rule, not its own System logic row.
- Write only rule groups the user gave facts for. Skip a group if no rule is needed.

## Only what is asked
- Don't write any content (rows, columns, examples) until the user requests it. A new sheet starts empty.

## No guessing
- Don't guess values or defaults. Ask at most 3 short questions.
- If an answer doesn't fit the values, ask before writing it.

## Working
- Make the change first, then ask about anything missing.
- Renumber BR IDs after adding or removing a rule.
- Send the file after each change.

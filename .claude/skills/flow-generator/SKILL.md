---
name: flow-generator
description: Create a user flow / flowchart for a Gallery App feature from a screenshot plus the user's short description (e.g. "create flow of Choose options"). Use whenever the user shares a feature image and asks for a flow, flowchart, process or state diagram for a requirement.
---

# Flow generator

Read and follow `Gallery App-Sprint 02/flowcharts/rules.md` first. It holds the user's feedback rules.

Turns one screenshot + one short description into a flowchart a BA/QA can review and dev can build from.

## Inputs (from the user)

1. A screenshot of the feature (storefront or editor).
2. One line on what to flow, e.g. "create flow of Choose options".

## Rules

- **Always start with a `Default` status.** It is the state the user sees before doing anything (e.g. "Product card shown, Choose options button hidden"). Every flow begins there.
- **Every step = status → next action.** Write each node as a status (what is on screen) and each arrow as the user/system action that moves to the next status. Never skip the action label on an arrow.
- **No guessing.** Only put in the flow what the image shows or the user said. If anything needed for the flow is unclear, STOP and ask the user before drawing.
- **Ask at most 3 questions**, in one message, numbered, each answerable in a few words (offer options where possible). Ask only what changes the flow (e.g. hover vs mobile tap, what happens after selecting an option, out-of-stock behaviour). If nothing is unclear, ask nothing and draw.
- Mark every decision as a diamond with labelled Yes/No (or option) branches. Every path ends in an end state (success, cancel or error).

## Steps

1. Read the screenshot. List, for yourself, the UI elements it shows (buttons, swatches, sizes, price, etc.).
2. Check the description against the image. Unclear point → ask (max 3 questions), wait for answers.
3. Write the flow:
   - **Status table** first:

     | # | Status | What the user sees | Next action → goes to |
     |---|--------|--------------------|-----------------------|
     | S0 | Default | … | Hover product card → S1 |

   - **Mermaid flowchart** (`flowchart TD`) of the same statuses and actions. Status nodes as rounded boxes `S0(["Default: …"])`, decisions as `{…}`, end states as `[[…]]`. Label every arrow `-->|action|`.
   - **Edge cases / QA notes**: 3–6 bullets a tester should cover (e.g. mobile with no hover, sold-out option, single-variant product), only those the answers or image support.
4. Save to `Gallery App-Sprint 02/flowcharts/<feature-name>.md` (kebab-case name) and show the flow in chat.
5. Offer to add the flow to the Sprint 02 design canvas.

## Output language

Short, plain sentences. Status names in Title Case (`Default`, `Hover`, `Options Open`, `Option Selected`).

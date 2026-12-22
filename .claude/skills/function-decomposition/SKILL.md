---
name: function-decomposition
description: Break a Gallery App feature (e.g. "Lookbook – Adjust column width for each block") into a function decomposition tree: feature → functions → sub-functions. Use whenever the user asks for function decomposition, a functional breakdown, or a feature tree for a requirement.
---

# Function decomposition

Turns one feature row (Editor Type + Feature + Solution + reference) into a function tree a BA/QA can review and dev can estimate from.

## Inputs

1. The feature: Editor Type, Feature name, Solution (from `Gallery App-Sprint 02/Feature.xlsx` if not given).
2. Reference link or screenshot, if any.

## Rules

- **No guessing.** Only add a function the feature row, the reference or the user's answers support.
- **Ask at most 3 questions** when something is unclear, in one message, numbered, each answerable in a few words (offer options). Ask only what changes the tree (e.g. which blocks, value range, mobile behaviour). Wait for answers before writing. If nothing is unclear, ask nothing.
- Anything still unknown after the answers goes to **Open questions**, never into the tree.
- Split by who does it: **Editor (merchant)** functions and **Storefront (shopper)** functions. Add **Data / save** only if the feature stores something new.
- Each function = verb + object ("Set column width", "Show block at set width"). One level = one idea. Stop at 3 levels.

## Steps

1. Read the feature row and reference. List the parts it touches.
2. Unclear point → ask (max 3 questions), wait.
3. Write the output:
   - **Decomposition table**

     | ID | Function | Sub-function | Description |
     |---|---|---|---|
     | F1 | Set column width | F1.1 Choose block | … |

   - **Mermaid tree** (`flowchart TD`): feature at top → F1, F2… → F1.1, F1.2…
   - **QA notes**: 3–6 bullets, one per key function, only those the answers support.
   - **Open questions**.
4. Save to `Gallery App-Sprint 02/decomposition/<feature-name>.md` (kebab-case) and show it in chat.

## Output language

Short sentences, full meaning.

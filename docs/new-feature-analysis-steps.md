# New feature analysis: my steps

Use this when I find a new feature that is not official yet.
Write it down in a note first, step by step.

## Process flow

```mermaid
flowchart TD
    A([New feature found]) --> B[1. Find template]
    B --> C[2. Define states]
    C --> D[3. Define flows]
    D --> E[4. Define UI editor]
    E --> F[5. Define risks]
    F --> G[6. Define cases]
    G --> H{Anything unclear?}
    H -- Yes --> I[Ask questions] --> C
    H -- No --> J([Note ready to review])
```

## Steps

### 1. Find template
- Find a real store or theme that already has this feature.
- Save the link and screenshots.

| Reference | Link | Screenshot | What to learn |
|---|---|---|---|
| | | | |

### 2. Define states
Every feature has at least 3 states.

| State | What the user sees | Next action |
|---|---|---|
| Default | | |
| In progress | | |
| After progress | | |

### 3. Define flows

| Flow type | Meaning | Steps |
|---|---|---|
| Main flow | The normal path, everything works. | |
| Alternative flow (sub-flow) | Another valid path to the same goal. | |
| Exceptional flow | Something goes wrong (error, empty, sold out, no network). | |

Draw the flow as a flowchart: status → next action.

### 4. Define UI editor
What the merchant can set in the app editor.

| Setting | Type (toggle, dropdown, color, text) | Options | Default value |
|---|---|---|---|
| | | | |

### 5. Define risks (related areas)
List other features or areas this change can affect.

| Related area | Possible impact | Check needed |
|---|---|---|
| | | |

### 6. Define cases
Test cases for QA, one row per case.

| ID | Case | Steps | Expected result | Flow type |
|---|---|---|---|---|
| TC01 | | | | Main |
| TC02 | | | | Alternative |
| TC03 | | | | Exceptional |

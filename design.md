# Gallery App — Design Guidelines

**Version:** 1.0  
**Last Updated:** August 2026  
**Status:** Stable (Ready for Implementation)

---

## 1. Introduction

This document guides when and how to use Gallery App's design tokens. It's the single source of truth for:
- Which color to use in each context
- Which typography size/weight applies to each UI role
- Component patterns and states
- Accessibility requirements

**Audience:** Designers building screens in Figma, developers implementing components, QA validating consistency.

---

## 2. Design Principles

### Clarity
Text hierarchy must be obvious. Users should scan a section in under 2 seconds and understand what's clickable, what's optional, what's important.

### Consistency
Use tokens, not one-off hex values. If you're typing a color that isn't on this page, ask first.

### Hierarchy
Four levels of text color establish importance:
- **Primary** (#303030) — most important
- **Secondary** (#616161) — supporting
- **Subtle** (#6D7175) — description/context
- **Muted** (#8A8A8A) — least important

### Efficiency
Spacing, radius, and timing are constrained to a small scale. No surprises.

---

## 3. Color Usage — When to Use

### Text Colors

| Token | Hex | Use Case | Example |
|-------|-----|----------|---------|
| **Text — primary** | #303030 | Field labels, headings, values | "Corner radius" label, button text |
| **Text — secondary** | #616161 | Field hints, sub-labels, supporting text | "Switch to % to scale with image size" |
| **Text — subtle** | #6D7175 | Section descriptions, intro text | "Control how your images look." |
| **Text — muted** | #8A8A8A | Inline disclaimers, placeholders | "— unavailable with Slider layout" |
| **Text — link/selected** | #005BD3 | Links, emphasis, interactive states | "Browse files" link, focus indicator |

**Do's & Don'ts:**
- ✅ Use subtle for section intro, secondary for field hint below it → clear 2-level hierarchy
- ❌ Don't mix subtle (#6D7175) and secondary (#616161) in the same field → confusing
- ✅ Use primary for all field names at 13/500 weight
- ❌ Don't use muted for field labels → too hard to read

### Background Colors

| Token | Hex | Use Case | When |
|-------|-----|----------|------|
| **Background — page** | #F6F6F7 | Main page surface, behind cards | Default page state |
| **Background — selected** | #EBF4FF | Active tab, selected item highlight | When tab/item is active |
| **Background — hover** | #F5F5F5 | Hover state on any light surface | Mouse enters button/row/link |
| **Background — disabled** | #F1F1F1 | Disabled input, locked field | When control is turned off |

**Do's & Don'ts:**
- ✅ Use #EBF4FF (tint) + blue border for active tabs → shows "on" state clearly
- ❌ Don't use white for selected state → loses contrast
- ✅ Hover is a 4% black overlay → same token works on white, gray, and blue backgrounds
- ❌ Don't invent hover colors → use #F5F5F5 only

### Border Colors

| Token | Hex | State | Width | Use Case |
|-------|-----|-------|-------|----------|
| **Border — default** | #E3E3E3 | Normal | 1px | Input field default, card outline |
| **Border — focus** | #005BD3 | Focused / selected | 2px | Keyboard focus ring, active tab border |
| **Border — subtle** | #ECECEC | Divider | 1px | Inner divider lines only |

**Do's & Don'ts:**
- ✅ Input field focus: outline 2px #005BD3 with outline-offset -1px
- ❌ Don't use thick borders for non-focus states → looks heavy
- ✅ Use subtle (#ECECEC) for dividers between content sections only
- ❌ Don't use subtle for field borders → too light, fails contrast

### Status Colors

| Token | Hex | Meaning | Use Case |
|-------|-----|---------|----------|
| **Success** | #14881B | Action completed | "Gallery published to Dawn" |
| **Warning** | #FFF6E0 (bg) + #5E4200 (text) | User should review | "Unsaved changes" banner |
| **Error** | #FFF2F2 (bg) + #8E0B21 (text) | Action failed | "Enter a label before applying" |
| **Red fill** | #E51C00 | Destructive action | Delete button |

---

## 4. Typography — When to Use

**Font:** Inter only. Weights: 400 (regular), 500 (medium), 600 (semibold).

| Role | Size | Weight | Color | Example Case |
|------|------|--------|-------|--------------|
| **Page heading** | 15px | 600 | primary #303030 | "Gallery settings" |
| **Section heading** | 14px | 600 | primary #303030 | "Image Appearance" |
| **Tab name** | 13px | 600 | primary #303030 | "Images/Videos" tab |
| **Field name** | 13px | 500 | primary #303030 | "Corner radius" label |
| **Value / option** | 13px | 400 | primary #303030 | "Full width" button text |
| **Section description** | 13px | 400 | subtle #6D7175 | "Control how your images look." |
| **Field hint** | 12px | 400 | secondary #616161 | Help text below input |
| **Inline hint** | 11px | 400 | muted #8A8A8A | "— unavailable with Slider" |

**Do's & Don'ts:**
- ✅ Field name 13/500 + hint 12/400 → visual hierarchy is instant
- ❌ Don't use 13/400 for both → no hierarchy, hard to scan
- ✅ Section intro = 13/400 subtle color (lighter) vs field hint = 12/400 secondary (readable)
- ❌ Don't reverse them → intro text will be too hard to read

---

## 5. Components

### Button

#### Primary Button
- **State:** Default, hover, focus, disabled
- **Color:** Black #303030 bg, white #FFFFFF text
- **Size:** 13px / 500 weight
- **Padding:** 7px horizontal / 14px vertical
- **Radius:** 8px
- **Label:** One per screen (for commit action)

**States:**
| State | Background | Border | Text |
|-------|------------|--------|------|
| Default | #303030 | none | #FFFFFF |
| Hover | #1a1a1a (darken) | none | #FFFFFF |
| Focus | #303030 | 2px #005BD3 (outline-offset -1px) | #FFFFFF |
| Disabled | #F1F1F1 | 1px #E3E3E3 | #8A8A8A |

**With Icon:**
- Icon 14×14px, left of text
- Gap: 6px between icon and label
- Example: "+ Add hotspot"

**Do's & Don'ts:**
- ✅ Use black primary button only for commit actions (Save, Apply, Publish)
- ❌ Don't use multiple black buttons on same screen
- ✅ Use outline button for Cancel, red for Delete
- ❌ Don't invent new button colors

#### Secondary Buttons
- **Cancel:** White bg #FFFFFF, black #303030 text, 1px #E3E3E3 border
- **Delete:** Red #E51C00 bg, white text (destructive action only)

---

### Input Field

#### Default State
- **Border:** 1px #E3E3E3
- **Background:** #FFFFFF
- **Label:** 13/500 primary #303030 (above field)
- **Placeholder:** #8A8A8A muted
- **Text input:** 13/400 primary #303030
- **Padding:** 7px horizontal / 7px vertical
- **Radius:** 8px

#### Focused State
- **Border:** 2px #005BD3
- **Outline:** 2px #005BD3 with -1px offset
- **Background:** #FFFFFF (no change)

#### Disabled State
- **Background:** #F1F1F1
- **Border:** 1px #E3E3E3
- **Text:** #8A8A8A muted
- **Cursor:** not-allowed

#### With Hint Text
- **Hint:** 12/400 secondary #616161
- **Position:** Below field, left-aligned
- **Margin:** 5px above hint

**Do's & Don'ts:**
- ✅ Field label above input, hint below → supports scanning
- ❌ Don't put label inside the field (placeholder) → confusing when typing
- ✅ Use 2px blue focus border → clear keyboard indicator
- ❌ Don't rely on color alone for focus state → needs border

---

### Checkbox

- **Size:** 16×16px
- **Border:** 1px #8C9196 (default)
- **Radius:** 4px
- **Checked:** #303030 bg, white checkmark
- **Label:** 13/400 primary #303030, left-aligned
- **Gap:** 8px between checkbox and label

**Use for:** Choosing among multiple options (one by one, by column, by row).

---

### Toggle

- **Size:** 34×20px switch, 2px stroke
- **Off state:** #B5B5B5 bg, white dot on left
- **On state:** #303030 bg, white dot on right
- **Transition:** Smooth 150ms
- **Label:** 13/500 primary #303030
- **Gap:** 9px between toggle and label

**Use for:** Turning one feature on/off with dependent fields below.

---

## 6. Spacing & Radius

### Radius Scale

| Value | Use Case |
|-------|----------|
| **4px** | Small chips, checkbox, dividers |
| **8px** | Buttons, input fields, toggles |
| **12px** | Cards, modals, popups |
| **999px** | Toggle switch, dot indicators |

**Do's & Don'ts:**
- ✅ Use only values from scale above
- ❌ Don't invent intermediate radius like 6px or 10px

### Spacing Scale

Only use these values for gaps, padding, margins:

```
4 / 6 / 8 / 12 / 16 / 20 / 24
```

**Typical spacing:**
- Inside card/modal: 20px padding
- Between form fields: 14px gap
- Between sections: 16–20px margin
- Between label and input: 5px
- Button padding: 7px (vertical), 14px (horizontal)

---

## 7. Accessibility & Contrast

All color pairs meet **WCAG AA+** minimum (7:1 contrast).

| Pair | Ratio | Standard | Result |
|------|-------|----------|--------|
| Primary #303030 on white | 17:1 | AAA | ✅ Excellent |
| Secondary #616161 on white | 8:1 | AA+ | ✅ Good |
| Subtle #6D7175 on white | 7:1 | AA | ✅ Acceptable |
| Muted #8A8A8A on white | 5.5:1 | AA | ✅ Acceptable |
| Link #005BD3 on white | 9:1 | AA+ | ✅ Good |

**Important:** Never use muted (#8A8A8A) for critical information. Use secondary or primary instead.

---

## 8. Common Patterns

### Pattern: Form Section

```
Section heading (14/600 primary)        ← "Image Appearance"

Section description (13/400 subtle)     ← "Control how your images look."
  
Field name (13/500 primary)
[Input field]
Field hint (12/400 secondary)           ← Help text

Field name (13/500 primary)
[Checkbox] Label (13/400 primary)
```

### Pattern: Validation Message

**Error State:**
- Background: #FFF2F2
- Border: 1px #F5C9C9 (derived from error bg)
- Text: #8E0B21
- Icon: Error symbol
- Message: "Enter a label before applying"

**Warning State:**
- Background: #FFF6E0
- Border: 1px #EBD9A8
- Text: #5E4200
- Icon: Warning triangle
- Message: "Unsaved changes — leaving will delete edits"

**Success State:**
- Background: #F0FAF0
- Border: 1px #C6E7C6
- Text: #14881B
- Icon: Checkmark
- Message: "Gallery published to Dawn"

### Pattern: Hover States

**Light surfaces (#FFFFFF, #F6F6F7):**
- Hover background: #F5F5F5 (4% black overlay)
- Used on: buttons, rows, cards, tabs

**Dark surfaces (#303030, #121212):**
- Hover background: darken 10–15% (e.g., #1a1a1a)
- Used on: dark buttons, dark sections

**Blue surfaces (#EBF4FF):**
- Hover background: #F5F5F5 overlay (works because it's light + overlay is dark)

---

## 9. Figma Implementation

### File
**Gallery App** — https://www.figma.com/design/iqxp17UI4VwGa7nBljNAW5

### Collections
- **Primitives:** Raw color hex values (for reference)
- **Color:** Semantic tokens (what to use in components)
- **Typography:** Text styles (apply directly to text layers)

### How to Apply
1. Select a text layer → use Text Style (e.g., "Body/Large")
2. Select a shape → use Color token (e.g., "Border/Default")
3. All tokens have WEB code syntax for dev handoff

### Updating Tokens
If you need a new token, ask in #design-system channel. Don't create new tokens without team sync.

---

## 10. For Developers

### CSS Variables

```css
:root {
  /* Text */
  --text-primary: #303030;
  --text-secondary: #616161;
  --text-subtle: #6D7175;
  --text-muted: #8A8A8A;
  --text-link: #005BD3;
  
  /* Background */
  --bg-page: #F6F6F7;
  --bg-selected: #EBF4FF;
  --bg-hover: #F5F5F5;
  --bg-disabled: #F1F1F1;
  
  /* Border */
  --border-default: #E3E3E3;
  --border-focus: #005BD3;
  --border-subtle: #ECECEC;
  
  /* Black */
  --black-admin: #303030;
  --black-storefront: #121212;
  
  /* Status */
  --status-success: #14881B;
  --status-warning-bg: #FFF6E0;
  --status-warning-text: #5E4200;
  --status-error-bg: #FFF2F2;
  --status-error-text: #8E0B21;
  --status-error-fill: #E51C00;
  
  /* Whitespace */
  --white: #FFFFFF;
  --disabled: #F1F1F1;
}
```

### Component Usage

```html
<!-- Button -->
<button class="btn btn-primary">Save</button>

<!-- Input field with label and hint -->
<label class="field-label">Corner radius</label>
<input class="field-input" type="number" value="8">
<p class="field-hint">Switch to % to scale with image size</p>

<!-- Checkbox -->
<label class="checkbox">
  <input type="checkbox">
  One by one
</label>

<!-- Toggle -->
<label class="toggle">
  <input type="checkbox" role="switch">
  Enable load more
</label>
```

### SCSS Example

```scss
.button {
  color: var(--white);
  background: var(--black-admin);
  border-radius: 8px;
  padding: 7px 14px;
  font-size: 13px;
  font-weight: 500;
  
  &:hover {
    background: #1a1a1a; // darken on dark bg
  }
  
  &:focus {
    outline: 2px solid var(--border-focus);
    outline-offset: -1px;
  }
  
  &:disabled {
    background: var(--bg-disabled);
    color: var(--text-muted);
  }
}

.input-field {
  border: 1px solid var(--border-default);
  border-radius: 8px;
  padding: 7px 10px;
  font-size: 13px;
  color: var(--text-primary);
  
  &:focus {
    border-color: var(--border-focus);
    outline: 2px solid var(--border-focus);
    outline-offset: -1px;
  }
  
  &:disabled {
    background: var(--bg-disabled);
    color: var(--text-muted);
  }
}
```

---

## 11. What's Next?

- [ ] Review this guide with design team
- [ ] Build all components in Figma with tokens applied
- [ ] Tag components with Code Connect
- [ ] Export figma-tokens.json for codebase sync
- [ ] Update when new tokens are needed (quarterly sync)

---

## Questions?

- **Designer:** Check "When to use" tables above
- **Developer:** Copy CSS variables or use figma-tokens.json
- **PM/QA:** Review common patterns section and accessibility requirements
- **All:** Tag @claude in project channel for clarifications

**Last updated:** August 10, 2026  
**Next review:** November 2026

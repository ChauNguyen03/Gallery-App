# Analysis: Choose options (Display multi options: size, color)

**Editor:** Lookbook
**Process:** [New feature analysis steps](../../docs/new-feature-analysis-steps.md)
**Flow file:** [choose-options.md](../flowcharts/choose-options.md)
**Design board:** https://claude.ai/artifact/DFN9pXm22QVMsub55SsQJL#artboard-Main

> ✅ = confirmed by me. ❓ = open question, not confirmed yet. 💡 = proposal, needs approval.

## 1. Find template

| Reference | Link | Screenshot | What to learn |
|---|---|---|---|
| Stiletto – Dresses | https://stiletto-theme-stiletto.myshopify.com/collections/dresses-1 | `references/` (Display multi options) | Hover shows "Choose options". Click shows color swatches and size buttons. |

## 2. Define states

| State | What the shopper sees | Next action |
|---|---|---|
| Default ✅ | Image, name, price, "5 colors, 5 sizes", Add to cart. Size, color and quantity are hidden. | Hover card → "Choose options" button shows. |
| Default + hover ✅ | Same as Default, plus the "Choose options" button. | Click "Choose options" → In progress. Mouse away → Default. |
| In progress (options open) ✅ | Color swatches, size buttons, quantity selector (− 1 +), Add to cart. | Pick color and size. Change quantity if needed. |
| After progress (option selected) ✅ | Same as Default. Summary shows "Color: Red, Size: M" and "Qty: 01". Add to cart. | Click Add to cart → product added. |

## 3. Define flows

```mermaid
flowchart TD
    S0(["Default<br/>&quot;5 colors, 5 sizes&quot; + Add to cart<br/>size, color, quantity hidden"])
    S1(["Hover<br/>'Choose options' shown"])
    S2(["Options open<br/>color, size, quantity − 1 +"])
    D1{"Color AND size<br/>selected?"}
    S3(["Option selected<br/>&quot;Color: Red, Size: M&quot;<br/>&quot;Qty: 01&quot;"])
    E[["Added to cart"]]
    X1[["❓ Add to cart with no selection"]]
    X2[["❓ Sold-out option"]]

    S0 -->|Hover card| S1
    S1 -->|Mouse away| S0
    S1 -->|Click Choose options| S2
    S2 -->|Pick color / size| D1
    S2 -->|Click − / +| S2
    D1 -->|No| S2
    D1 -->|Yes| S3
    S3 -->|Click Add to cart| E
    S0 -.->|Click Add to cart| X1
    S2 -.->|Pick sold-out option| X2
```

| Flow type | Steps |
|---|---|
| **Main flow** ✅ | 1. Hover card. 2. Click "Choose options". 3. Pick color. 4. Pick size. 5. Card shows "Color: Red, Size: M" and "Qty: 01". 6. Click Add to cart. 7. Product added with the selected color, size and quantity. |
| **Alternative flow 1** ✅ | Pick size first, then color. Same result as main flow. |
| **Alternative flow 2** ✅ | In options open, click + to set quantity to 2 or more, then pick color and size. Added quantity = chosen quantity. |
| **Alternative flow 3** ✅ | Hover, then move mouse away without clicking. Card goes back to Default. |
| **Alternative flow 4** ❓ | After selection, shopper wants to change color or size. How? |
| **Exceptional flow 1** ❓ | Click Add to cart in Default or before both options are picked. Open options, show error, or add default variant? |
| **Exceptional flow 2** ❓ | A color or size is sold out. Hidden, disabled or selectable? |
| **Exceptional flow 3** ❓ | Mobile (no hover). How does "Choose options" show? |
| **Exceptional flow 4** ❓ | Product has only one option (e.g. only size). What does the summary show? |

## 4. Define UI editor

Not defined yet. All rows below are 💡 proposals for discussion.

| Setting | Type | Options | Default value |
|---|---|---|---|
| 💡 Show "Choose options" | Toggle | On / Off | ❓ |
| 💡 Button display | Dropdown | Hover / Static button | ❓ |
| 💡 Show option summary ("5 colors, 5 sizes") | Toggle | On / Off | ❓ |
| 💡 Show quantity selector | Toggle | On / Off | ❓ |
| 💡 Color option style | Dropdown | Swatch / Button | ❓ |

## 5. Define risks (related areas)

| Related area | Possible impact | Check needed |
|---|---|---|
| Add to cart display (Sprint 02, row 6) | Both features change the Add to cart button. Settings may conflict. | Hover and static modes work with Choose options. |
| Divider line between cards (row 7) | Card height grows when options open. Lines may break or shift. | Lines stay aligned in all states. |
| Product card layout | Open card is taller than Default. Grid rows may jump. | Other cards in the row do not move or overlap. |
| Product variants | Wrong variant can be added. | Cart variant = selected color + size. |
| Cart / quantity | Wrong quantity can be added. | Cart quantity = chosen quantity. Minimum is 1. |
| Theme styles | Theme CSS may change swatch or button look. | Check on 2–3 themes. |

## 6. Define cases

| ID | Case | Steps | Expected result | Flow type |
|---|---|---|---|---|
| TC01 | Default view | Open lookbook page. | "5 colors, 5 sizes" and Add to cart show. Size, color, quantity hidden. "Choose options" hidden. | Main |
| TC02 | Hover shows button | Hover card. | "Choose options" shows. | Main |
| TC03 | Mouse away hides button | Hover, then move mouse away. | "Choose options" hides. Card back to Default. | Alternative |
| TC04 | Open options | Click "Choose options". | Color swatches, size buttons and quantity (− 1 +) show. | Main |
| TC05 | Pick color only | Pick a color. | Color marked as selected. Card stays open. | Main |
| TC06 | Pick color and size | Pick color, then size. | Card shows "Color: Red, Size: M" and "Qty: 01". | Main |
| TC07 | Size first | Pick size, then color. | Same as TC06. | Alternative |
| TC08 | Quantity + | In options open, click + twice. | Quantity shows 3. | Alternative |
| TC09 | Quantity minimum | Quantity is 1. Click −. | Quantity stays 1. | Alternative |
| TC10 | Quantity in summary | Set quantity 2. Pick color and size. | Summary shows quantity 2 ("Qty: 02"? see question 7). | Alternative |
| TC11 | Add to cart | After TC06, click Add to cart. | Cart has the product with the selected color, size, quantity 1. | Main |
| TC12 | Add with quantity | After TC10, click Add to cart. | Cart quantity is 2. | Alternative |
| TC13 | Add before selection | In Default, click Add to cart. | ❓ Expected result not defined. | Exceptional |
| TC14 | Sold-out option | Open options on a product with a sold-out size. | ❓ Expected result not defined. | Exceptional |
| TC15 | Mobile | Open the page on mobile. | ❓ Expected result not defined. | Exceptional |

## Open questions

1. Add to cart before color and size are picked: what happens?
2. Sold-out color or size: hidden, disabled or selectable?
3. Mobile with no hover: how does "Choose options" show?
4. After selection: how does the shopper change color or size?
5. After Add to cart: what feedback shows (cart drawer, message, button state)?
6. Product with one option only: what does the summary show?
7. Quantity format: is it always 2 digits ("Qty: 01", "Qty: 10")?
8. UI editor: which settings does the merchant get?

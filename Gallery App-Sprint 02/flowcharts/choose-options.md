# Flow — Choose options (Lookbook: Display multi options)

**Feature:** Display multi options (size, color)
**Reference:** https://stiletto-theme-stiletto.myshopify.com/collections/dresses-1

## Status table

| # | Status | What the shopper sees | Next action → goes to |
|---|--------|-----------------------|-----------------------|
| S0 | Default | Product card: image, name, price, option summary ("5 colors, 5 sizes"), "Add to cart" button. Size and color are **not** shown. "Choose options" button hidden. | Hover product card → S1 |
| S1 | Hover | "Choose options" button shown on the product card. | Click "Choose options" → S2 · Move mouse away → S0 |
| S2 | Options Open | Color swatches and size buttons displayed. "Add to cart" button shown. A picked option is marked as selected. | Select size and color → both selected? Yes → S3 · No → select the missing option (stay in S2) |
| S3 | Option Selected | Same as Default, but the summary line shows the selection, e.g. **"Color: Red, Size: M"**. "Add to cart" button shown. | Click "Add to cart" → End |
| End | Added to Cart | Product with the selected size and color is added to the cart. | — |

## Flowchart

```mermaid
flowchart TD
    S0(["S0 Default<br/>Image, name, price, &quot;5 colors, 5 sizes&quot;<br/>+ Add to cart button<br/>Size & color not shown"])
    S1(["S1 Hover<br/>'Choose options' button shown"])
    S2(["S2 Options Open<br/>Color swatches & size buttons displayed"])
    D1{"Size AND color<br/>both selected?"}
    S3(["S3 Option Selected<br/>Same as Default, summary =<br/>&quot;Color: Red, Size: M&quot;<br/>+ Add to cart button"])
    E[["End: Added to cart"]]

    S0 -->|Hover product card| S1
    S1 -->|Move mouse away| S0
    S1 -->|Click 'Choose options'| S2
    S2 -->|Select size / color| D1
    D1 -->|No: select missing option| S2
    D1 -->|Yes| S3
    S3 -->|Click 'Add to cart'| E
```

## QA notes

- Default: option summary ("5 colors, 5 sizes") and "Add to cart" button are visible; size and color are not.
- Hover in / out: "Choose options" appears on hover and hides when the mouse leaves (S1 → S0).
- Click "Choose options" → color swatches and size buttons are displayed.
- "Add to cart" button is visible in every status.
- Only size, or only color, selected → card stays in Options Open; the picked option is marked.
- Both selected → card returns to the Default layout and the summary line shows the selection (e.g. "Color: Red, Size: M").
- Click "Add to cart" with size and color selected → cart contains the product with the **selected** size and color.

## Open questions (not in this flow yet)

1. Click "Add to cart" **before** size and color are selected (S0, S2): what happens? (open options, error message, or add default variant)
2. Mobile (no hover): how is "Choose options" shown?
3. Sold-out size or color: hidden, disabled or selectable?
4. After "Add to cart": what feedback does the shopper see (cart drawer, message, button state)?
5. In Option Selected (S3): how does the shopper change the size or color? (hover → "Choose options" again?)

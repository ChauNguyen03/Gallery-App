# Flow — Choose options (Lookbook: Display multi options)

**Feature:** Display multi options (size, color)
**Reference:** https://stiletto-theme-stiletto.myshopify.com/collections/dresses-1

## Status table

| # | Status | What the shopper sees | Next action → goes to |
|---|--------|-----------------------|-----------------------|
| S0 | Default | Product card (image, name, price, option summary e.g. "5 colors, 5 sizes"). Size and color are **not** shown. "Choose options" button hidden. | Hover product card → S1 |
| S1 | Hover | "Choose options" button shown on the product card. | Click "Choose options" → S2 · Move mouse away → S0 |
| S2 | Options Open | Size and color options displayed. Nothing selected. No "Add to cart" button. | Select a size and/or a color → S3 |
| S3 | Option Selected | Selected size / color shown as selected. | Size **and** color selected? Yes → S4 · No → select the missing option → S3 |
| S4 | Ready to Add | Selected size and color shown + "Add to cart" button displayed. | Change size or color → S4 · Click "Add to cart" → End |
| End | Added to Cart | Product with the selected size and color is added to the cart. | — |

## Flowchart

```mermaid
flowchart TD
    S0(["S0 Default<br/>Product card + &quot;5 colors, 5 sizes&quot;<br/>Size & color not shown"])
    S1(["S1 Hover<br/>'Choose options' button shown"])
    S2(["S2 Options Open<br/>Size & color displayed<br/>nothing selected"])
    S3(["S3 Option Selected<br/>selected size / color shown"])
    D1{"Size AND color<br/>both selected?"}
    S4(["S4 Ready to Add<br/>selected size & color +<br/>'Add to cart' button"])
    E[["End: Added to cart"]]

    S0 -->|Hover product card| S1
    S1 -->|Move mouse away| S0
    S1 -->|Click 'Choose options'| S2
    S2 -->|Select size or color| S3
    S3 --> D1
    D1 -->|No: select missing option| S3
    D1 -->|Yes| S4
    S4 -->|Change size or color| S4
    S4 -->|Click 'Add to cart'| E
```

## QA notes

- Default: size and color are not visible before "Choose options" is clicked.
- Hover in / out: button appears on hover and hides when the mouse leaves (S1 → S0).
- Only size, or only color, selected → "Add to cart" must **not** show.
- Both selected → "Add to cart" shows; selected size and color are visibly marked.
- Change size or color after both are selected → selection updates, "Add to cart" stays.
- Click "Add to cart" → cart contains the product with the **selected** size and color.

## Open questions (not in this flow yet)

1. Mobile (no hover): how is "Choose options" shown?
2. Sold-out size or color: hidden, disabled or selectable?
3. After "Add to cart": what feedback does the shopper see (cart drawer, message, button state)?

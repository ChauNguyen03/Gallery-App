# Function decomposition: Adjust column width for each block

**Editor:** Lookbook
**Solution:** Allow merchant to set the number of columns each block takes, e.g. Main image = 3 columns, Product card = 1 column.
**Reference:** https://stiletto-theme-stiletto.myshopify.com/collections/dresses-1
**Design board:** https://claude.ai/artifact/DFN9pXm22QVMsub55SsQJL#artboard-04-Column-width

## Confirmed rules

- Blocks with a column width: **main image** and **product card** only.
- Grid: **4 columns**. Each block takes **1 to 4** columns.
- Mobile: all blocks **stack to 1 column** (full width).

## Decomposition table

| ID | Function | Sub-function | Description |
|---|---|---|---|
| **Editor (merchant)** | | | |
| F1 | Select block | F1.1 Select main image block | Merchant picks the main image block to set its width. |
| | | F1.2 Select product card block | Merchant picks a product card block to set its width. |
| F2 | Set column width | F2.1 Choose number of columns | Merchant sets 1, 2, 3 or 4 columns for the selected block. |
| | | F2.2 Limit value to 1–4 | Values below 1 or above 4 are not allowed. |
| **Data / save** | | | |
| F3 | Save column width | F3.1 Save width per block | Each block keeps its own column value. |
| **Storefront (shopper)** | | | |
| F4 | Show block at set width (desktop) | F4.1 Show main image at its width | Main image spans its set columns out of 4. |
| | | F4.2 Show product card at its width | Product card spans its set columns out of 4. |
| F5 | Show blocks on mobile | F5.1 Stack all blocks to 1 column | On mobile, every block is full width, whatever its desktop value. |

## Tree

```mermaid
flowchart TD
    A["Adjust column width for each block"]
    A --> E["Editor (merchant)"]
    A --> D["Data / save"]
    A --> S["Storefront (shopper)"]
    E --> F1["F1 Select block"]
    F1 --> F11["F1.1 Select main image block"]
    F1 --> F12["F1.2 Select product card block"]
    E --> F2["F2 Set column width"]
    F2 --> F21["F2.1 Choose 1–4 columns"]
    F2 --> F22["F2.2 Limit value to 1–4"]
    D --> F3["F3 Save column width"]
    F3 --> F31["F3.1 Save width per block"]
    S --> F4["F4 Show block at set width (desktop)"]
    F4 --> F41["F4.1 Main image at its width"]
    F4 --> F42["F4.2 Product card at its width"]
    S --> F5["F5 Show blocks on mobile"]
    F5 --> F51["F5.1 Stack all blocks to 1 column"]
```

## QA notes

- F1: Only main image and product card blocks show the column width setting. Other blocks do not.
- F2: Values 1, 2, 3 and 4 are accepted. 0 and 5 are not.
- F3: Save, reload the editor. Each block keeps its own value.
- F4: Desktop with main image = 3, product card = 1. Main image spans 3 of 4 columns, card spans 1.
- F4: Main image = 4. Main image takes the full row.
- F5: Mobile. Every block is full width, whatever its desktop value.

## Open questions

1. Default width for a new main image block and a new product card block?
2. Widths in one row add up to more than 4 (e.g. 3 + 2): does the block wrap to the next row, or is the value refused?
3. Tablet: desktop widths or stack like mobile?

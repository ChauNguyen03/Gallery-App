# Function decomposition: Adjust column width for each block

**Editor:** Lookbook
**Solution:** Allow merchant to set the number of columns each block takes, e.g. Main image = 3 columns, Product card = 1 column.
**Reference:** https://stiletto-theme-stiletto.myshopify.com/collections/dresses-1
**Design board:** https://claude.ai/artifact/DFN9pXm22QVMsub55SsQJL#artboard-04-Column-width

> Only what the feature row and reference show. Everything not confirmed is in Open questions.

## Decomposition table

| ID | Function | Sub-function | Description |
|---|---|---|---|
| **Editor (merchant)** | | | |
| F1 | Select block | F1.1 Select main image block | Merchant picks the main image block to set its width. |
| | | F1.2 Select product card block | Merchant picks a product card block to set its width. |
| F2 | Set column width | F2.1 Enter number of columns | Merchant sets how many columns the selected block takes (e.g. 3 or 1). |
| **Data / save** | | | |
| F3 | Save column width | F3.1 Save width per block | Each block keeps its own column value. |
| **Storefront (shopper)** | | | |
| F4 | Show block at set width | F4.1 Show main image at its width | Main image spans its set columns (e.g. 3). |
| | | F4.2 Show product card at its width | Product card spans its set columns (e.g. 1). |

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
    F2 --> F21["F2.1 Enter number of columns"]
    D --> F3["F3 Save column width"]
    F3 --> F31["F3.1 Save width per block"]
    S --> F4["F4 Show block at set width"]
    F4 --> F41["F4.1 Show main image at its width"]
    F4 --> F42["F4.2 Show product card at its width"]
```

## QA notes

- F1: Merchant can select the main image block and a product card block.
- F2: Set main image = 3 columns, product card = 1 column. Values are accepted.
- F3: Save, reload the editor. Each block keeps its own value.
- F4: On the storefront, main image spans 3 columns and product card spans 1 column.
- F3/F4: Change one block's width. Other blocks do not change.

## Open questions

1. Which blocks can have a column width: main image and product card only, or text block and others too?
2. Grid size: how many columns in total, and what is the allowed range per block (e.g. 1–3)?
3. Mobile: do blocks keep their widths, or stack to 1 column?
4. Default width for a new block?
5. Total width in a row is more than the grid: wrap to next row, or block the value?

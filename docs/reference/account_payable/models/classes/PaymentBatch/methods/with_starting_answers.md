# with_starting_answers

`cells` (`decisions_by_cell`) and, for `viewer`, who finalizes, what the columns before hers agreed on.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def with_starting_answers(viewer, cells)
```

## Remarks

The lines she has not answered carry `starting_answers` as a `LineDecision` that is not saved and has `suggested`
set: drawn to her, nobody else's cells hold them, and nothing here writes them. For the page that draws them; what
is handed on as answered (the PDF, the workbook, a total) is `cells`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `viewer` | - | - |
| `cells` | - | - |

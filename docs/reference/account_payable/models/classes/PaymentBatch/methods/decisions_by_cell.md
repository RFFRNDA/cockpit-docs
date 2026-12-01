# decisions_by_cell

`{(line id, user id): LineDecision}`: the cells of this batch's matrix that hold a decision, in one query.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def decisions_by_cell(hidden)
```

## Remarks

What was answered, stored: nothing a reader is shown that nobody gave. A column of `hidden`
(`hidden_column_ids`) has no cells.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `hidden` | - | - |

# final_column_waits

Is the proposal in review with a column ahead of the final one still to answer?

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def final_column_waits(columns=None)
```

## Remarks

Until then the final column has no starting answers (`starting_answers`), nobody but whoever finalizes reads it
(`hidden_column_ids`), and she is waiting, not late (`unanswered`). `columns` is `column_users()` for a caller that
has read it already.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `columns` | - | `None` |

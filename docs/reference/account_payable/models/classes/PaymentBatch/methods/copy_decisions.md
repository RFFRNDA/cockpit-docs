# copy_decisions

Make `to_user`'s column a copy of `from_user`'s: a line `from_user` left open is cleared too.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def copy_decisions(from_user, to_user)
```

## Remarks

Under review and in the matrix alike: the column is copied onto the one `to_user` may write
(`_refuse_column_writer`), in the stage that column is written in (`_stage`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `from_user` | - | - |
| `to_user` | - | - |

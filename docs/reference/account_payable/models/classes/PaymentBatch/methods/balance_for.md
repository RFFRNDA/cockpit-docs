# balance_for

Opening balance left if `user`'s column were followed; `lines` and `decisions` as for `approved_total_idr_for`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def balance_for(user, lines=None, decisions=None)
```

## Remarks

Only the approved lines paid out of cash are taken from it (`_cash_ids`). None without an opening balance, or
when such a line's currency has no rate: a partial sum would be a wrong balance, not a smaller one.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |
| `lines` | - | `None` |
| `decisions` | - | `None` |

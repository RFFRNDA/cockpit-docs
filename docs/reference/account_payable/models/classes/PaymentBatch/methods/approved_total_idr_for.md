# approved_total_idr_for

IDR total of the lines `user` approved; None if one has no rate.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def approved_total_idr_for(user, lines=None, decisions=None)
```

## Remarks

`lines` (this batch's) and `decisions` (`decisions_by_cell`) are rows the caller already holds: the matrix
totals every column from them with no query per person. Without them, one query.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |
| `lines` | - | `None` |
| `decisions` | - | `None` |

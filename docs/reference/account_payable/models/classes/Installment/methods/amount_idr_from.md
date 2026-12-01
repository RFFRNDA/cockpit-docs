# amount_idr_from

`amount` in IDR at the rate in force on `due_date`, else on the AP's own day; None without a rate.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `Installment`

```python
def amount_idr_from(rates=None)
```

## Remarks

The AP's own day is the one `APEntry.amount_idr_from` converts at, so a
whole termin without a due date matches the AP's IDR figure. The rate
is ours (`currency.CurrencyConverter`), not the one ERP booked on the
payment document.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rates` | - | `None` |

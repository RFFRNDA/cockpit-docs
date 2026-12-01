# unscheduled_amount

`amount` not yet split into installments, in the AP's own currency.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def unscheduled_amount(installments=None)
```

## Remarks

`installments` is every installment of this AP when the caller already holds them (a prefetch), so a list of
APs costs no query per row (the AP Agent's feed reads 18,500); without it, one query. The write paths call it
on the row `_lock_open` read again, so they get the database's own figure under the lock. An installment ERP
paid for less than its amount counts at what was paid: the rest is owed, and a payment that comes for it
has room. The prefetch form counts every installment at its amount.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `installments` | - | `None` |

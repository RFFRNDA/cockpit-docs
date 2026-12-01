# unpaid_by_day

`({day: IDR}, skipped)`: what the open APs here still owe, on the day it is planned.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def unpaid_by_day(today, rates)
```

## Remarks

Unpaid is `amount` less what went out, by the rule of `_status`: live
posted ERP payments, or for an AP without ERP payments the installments
treasury recorded paid. An unpaid installment due after `today` lands on
its due date; the rest (overdue, or not split into installments yet) is
owed now and lands on tomorrow, the first day a projection counts.`skipped` counts APs whose currency has no rate to IDR at all.

Three queries of plain tuples whatever the number of APs: the open
filter runs once, and no model instance is built.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |
| `rates` | - | - |

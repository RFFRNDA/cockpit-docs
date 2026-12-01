# payment_batch_allocation_days

The days an allocation can be chosen from that match `q`, newest first: the source of the dropdown on the card.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def payment_batch_allocation_days(request)
```

## Remarks

The answer is the contract of `data-combobox-src` (`finance.views.center_search`): `results` as `{id, label}` and`truncated` when more days match than `ALLOCATION_DAYS`. What is searched is the label of the day, so a day, an amount
and the name of a source all find it. The page itself carries the one day it rests on.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

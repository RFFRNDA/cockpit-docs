# currency_in_force

The currency of the price in force on ``on_date`` as a query expression, for a filter of a list of routes.

## Definition

- **Type:** Method
- **Namespace:** `scm.models`
- **Class:** `VendorCandidateMatrix`

```python
def currency_in_force(on_date)
```

## Remarks

The rule of :meth:`current_price`, which needs the history of each route loaded: of the rows effective on or
before the day, the first in `VendorPriceHistory.Meta.ordering`. The admin writes the same rule for the price
(`scm/admin.py`, `price_in_force`, marked there with the one home it is to have).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `on_date` | - | - |

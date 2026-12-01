# set_price

Record a price from ``effective_date`` on, unless the row there already says so.

## Definition

- **Type:** Method
- **Namespace:** `scm.models`
- **Class:** `VendorCandidateMatrix`

```python
def set_price(unit_price, currency, effective_date)
```

## Remarks

Appends rather than overwrites: a second price for the same date keeps
the first one in the history.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `unit_price` | - | - |
| `currency` | - | - |
| `effective_date` | - | - |

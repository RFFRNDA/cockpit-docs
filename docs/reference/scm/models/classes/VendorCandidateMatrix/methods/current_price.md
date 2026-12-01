# current_price

The history row in force on ``on_date`` (today by default), or None.

## Definition

- **Type:** Method
- **Namespace:** `scm.models`
- **Class:** `VendorCandidateMatrix`

```python
def current_price(on_date=None)
```

## Remarks

The latest effective date not after that day; on one date the row
written last. Reads ``price_history`` through the related manager, so a
caller listing many matrices prefetches it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `on_date` | - | `None` |

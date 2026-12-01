# total_idr

The IDR the `rows` come to at the rates of `day`; None without rows, or when one has no rate.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `OpeningBalance`

```python
def total_idr(rows, day, rates=None)
```

## Remarks

A partial sum would pass for the whole cash on hand, so a missing rate leaves the total unknown.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rows` | - | - |
| `day` | - | - |
| `rates` | - | `None` |

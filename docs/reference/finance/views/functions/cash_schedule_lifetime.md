# cash_schedule_lifetime

Net cash flow over all recorded entries, not the page window.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def cash_schedule_lifetime(request)
```

## Remarks

Fetched after the page opens (like the coverage notice): it adds up every
actual entry, which the first paint should not pay.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

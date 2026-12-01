# urgency_level

`UrgencyLevel` from how near `next_used_date` and `start_by` are, or None when neither is near.

## Definition

- **Type:** Method
- **Namespace:** `pinishi.models`
- **Class:** `PurchasingPlan`

```python
def urgency_level(today)
```

## Remarks

Critical: the use date passed, or the goods cannot arrive in time even if everything starts today
(`projected_arrival`); a passed `start_by` is that second case. High and medium: the nearer of the two
dates within `URGENCY_HIGH_DAYS` or `URGENCY_MEDIUM_DAYS`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |

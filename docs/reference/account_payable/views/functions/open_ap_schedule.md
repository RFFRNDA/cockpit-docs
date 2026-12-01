# open_ap_schedule

What the open APs still owe per day in IDR, for the cash flow timeline.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def open_ap_schedule(request)
```

## Remarks

Served from this app so its access rule decides who sees AP figures there,
and so the timeline reads AP without its app importing this one.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

# receipts

Every receipt of a PO line since `review.lead_time_since`, with its PO, vendor, value, and how far its PO line is billed, of every project or of one (`project`). The totals are over the project's or the whole read's, as Stock's are.

## Definition

- **Type:** Function
- **Namespace:** `warehouse.views`

```python
def receipts(request)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

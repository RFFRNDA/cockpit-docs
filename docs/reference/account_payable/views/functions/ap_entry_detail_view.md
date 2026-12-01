# ap_entry_detail_view

One AP: its ERP payments, installments and risk. For payment approval members and analytics readers.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_entry_detail_view(request, pk)
```

## Remarks

Treasury reviews a split the sync could not match here, so the people in
the approval flow reach it without reading the analytics.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

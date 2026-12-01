# account_documents

Drawer for one control account: its figures and materials from the last sync, at once.

## Definition

- **Type:** Function
- **Namespace:** `budget_cash.views`

```python
def account_documents(request, account_id)
```

## Remarks

Its PO and vendor bill lines are read live from the ERP, which can take long, so
the drawer names where they come from and the page fetches them after it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `account_id` | - | - |

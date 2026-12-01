# vendor_table_spec

The vendor list as a table.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def vendor_table_spec(counts=None)
```

## Remarks

The rows are objects, not a queryset (`VendorRow`): each joins what the vendor owes, its open anomalies and its
latest verification, which come from three queries, so the search and the "Show" filter read the objects. The search box is `q` and the box is `show`, as the old search form
and tabs spelled them, so a saved link keeps working. `counts` is how many vendors each "Show" option would leave.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `counts` | - | `None` |

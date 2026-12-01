# waiting_rows

Every payment that waits, the held ones first: the rows of the attention table.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.attention`

```python
def waiting_rows(*, payments, lookalikes, usage=False)
```

## Remarks

The payments and approvals are rows for whoever syncs from ERP (`payments`), the vendors whose names read alike for
whoever answers them (`lookalikes`, `rbac.VENDORS`), the documents of the facility usage lists for whoever reads those
(`usage`, `rbac.FACILITY`), so the caller says which to build; none unless asked.

A row is built only when a reader slices or iterates it out, so the page builds its own 25.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `payments` | - | - |
| `lookalikes` | - | - |
| `usage` | - | `False` |

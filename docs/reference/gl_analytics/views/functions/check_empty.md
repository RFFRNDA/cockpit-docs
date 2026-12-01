# check_empty

Render the empty state when the ledger has no rows.

## Definition

- **Type:** Function
- **Namespace:** `gl_analytics.views`

```python
def check_empty(request, has_rows=False)
```

## Remarks

has_rows=True means the page's own query already returned rows, which proves
the ledger is not empty, so the exists() query is skipped.

ponytail: has_rows=False always runs exists(), even for a page whose query
covers the whole ledger and so already knows it is empty. That costs one
extra query on an empty ledger only; a tri-state flag would remove it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `has_rows` | - | `False` |

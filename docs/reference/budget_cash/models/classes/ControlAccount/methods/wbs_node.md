# wbs_node

The WBS node of this project whose ERP id is `erp_wbs_id`, or None until the WBS sync brought it.

## Definition

- **Type:** Method
- **Namespace:** `budget_cash.models`
- **Class:** `ControlAccount`

```python
def wbs_node()
```

## Remarks

Read, never stored: the WBS sync drops and remakes nodes between two budget syncs, and a stored link went
stale or null while the id still named the node. A list fills it for every row at once (`attach_wbs_nodes`).

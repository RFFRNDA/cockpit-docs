# cbs_coverage

How full the CBS is and how the WBS lines up with it. Admin-only, read-only.

## Definition

- **Type:** Function
- **Namespace:** `project_finance.views`

```python
def cbs_coverage(request)
```

## Remarks

Same gate as the WBS sync page (`_boleh_tarik_erp`): the queries load the
shared ERP server, and the figures are counts, not amounts.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

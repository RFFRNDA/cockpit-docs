# download_project_log_excel

The entries of one project, both sides, as Excel: the project page's two tables in one file.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def download_project_log_excel(request, pk=None)
```

## Remarks

Everything else is `download_center_log_excel`'s, including what "Filtered" means; the period the
page was opened with narrows both the plain and the filtered file, as it narrows the tables.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | `None` |

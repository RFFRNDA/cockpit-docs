# wbs_picture

How much of the project's WBS is filled in the ERP, as the last WBS sync stored it, and what each IPP line cannot be judged on because of it.

## Definition

- **Type:** Function
- **Namespace:** `budget_cash.services`

```python
def wbs_picture(project, today: date | None = None) -> WbsPicture
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `project` | - | - |
| `today` | `date \| None` | `None` |

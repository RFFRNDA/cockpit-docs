# drop_rows_of_deleted_reports

Delete the rows of `agent` whose report is gone, and return how many.

## Definition

- **Type:** Method
- **Namespace:** `ai_core.models`
- **Class:** `AiReportIndex`

```python
def drop_rows_of_deleted_reports(agent)
```

## Remarks

A deleted report (its project deleted, say) left its row behind, and
the scheduled run then took that row for "already analysed today".
Without `agent.report_model` nothing can be checked, so nothing goes.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `agent` | - | - |

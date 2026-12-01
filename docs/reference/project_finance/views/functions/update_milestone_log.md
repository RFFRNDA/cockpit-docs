# update_milestone_log

Endpoint POST JSON untuk memperbarui `planned_finish` dan `actual_finish` pada `WorkflowTask` serta menyinkronkan `CostItem.actual_step`.

## Definition

- **Type:** Function
- **Namespace:** `project_finance.views`

```python
def update_milestone_log(request, cost_item_id, milestone_id)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `cost_item_id` | - | - |
| `milestone_id` | - | - |

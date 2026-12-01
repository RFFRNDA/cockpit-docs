# StrategicDirection

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.models`
- **Bases:** `models.Model`

```python
class StrategicDirection
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | - |
| [actual_end_date](attributes/actual_end_date.md) | - |
| [actual_start_date](attributes/actual_start_date.md) | - |
| [budgeted_cost](attributes/budgeted_cost.md) | - |
| [category](attributes/category.md) | - |
| [component_name](attributes/component_name.md) | - |
| [critical_path](attributes/critical_path.md) | - |
| [health_status](attributes/health_status.md) | - |
| [latest_completed_stage](attributes/latest_completed_stage.md) | - |
| [lead_engineer](attributes/lead_engineer.md) | - |
| [material_status](attributes/material_status.md) | - |
| [plan_end_date](attributes/plan_end_date.md) | - |
| [plan_start_date](attributes/plan_start_date.md) | - |
| [progress](attributes/progress.md) | Completion percentage: the cumulative progress of the latest report, 0 before any. |
| [quality_clear](attributes/quality_clear.md) | - |
| [task_id](attributes/task_id.md) | - |
| [weightage](attributes/weightage.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [file_report](methods/file_report.md) | Save `report` on this direction with its cumulative progress, the increment applied and clamped to 0-100. |
| [initialize_lifecycle](methods/initialize_lifecycle.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `ApprovalStatusChoices` | - |
| `CategoryChoices` | - |
| `HealthStatusChoices` | - |

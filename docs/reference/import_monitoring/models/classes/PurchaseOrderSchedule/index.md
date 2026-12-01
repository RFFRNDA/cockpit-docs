# PurchaseOrderSchedule

Tracks planned vs actual dates for each workflow stage of a Purchase Order.

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class PurchaseOrderSchedule
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_date](attributes/actual_date.md) | - |
| [planned_date](attributes/planned_date.md) | - |
| [po](attributes/po.md) | - |
| [remark](attributes/remark.md) | - |
| [stage_index](attributes/stage_index.md) | - |
| [stage_name](attributes/stage_name.md) | Name of the stage this schedule is for, read from `stage_index` like `PurchaseOrder.stage`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# EVMSnapshot

Cumulative planned value, earned value and cost of one cost item up to a date.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class EVMSnapshot
```

## Remarks

Per item only. A WBS figure is the sum of its items' snapshots; a WBS-level
row next to them was counted twice by any rollup that read both.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | - |
| [actual_milestone](attributes/actual_milestone.md) | - |
| [cost_item](attributes/cost_item.md) | - |
| [earned_value](attributes/earned_value.md) | - |
| [milestone_status](attributes/milestone_status.md) | - |
| [planned_milestone](attributes/planned_milestone.md) | - |
| [planned_value](attributes/planned_value.md) | - |
| [snapshot_date](attributes/snapshot_date.md) | - |
| [updated_by](attributes/updated_by.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

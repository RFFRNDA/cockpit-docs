# initialize_planned_milestone_dates

Populates the planned_date column for all milestones related to this cost item's workflow using your existing cumulative weight distribution logic.

## Definition

- **Type:** Method
- **Namespace:** `project_finance.models`
- **Class:** `CostItem`

```python
def initialize_planned_milestone_dates(is_new=False)
```

## Remarks

``is_new`` skips the read of existing tasks: a row inserted a moment ago has none.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `is_new` | - | `False` |

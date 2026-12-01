# cash_flows_by_project

`{(direction, lower-case code): [(date, amount, currency, is_actual, updated)]}` for these project codes.

## Definition

- **Type:** Function
- **Namespace:** `budget_cash.services`

```python
def cash_flows_by_project(codes) -> dict
```

## Remarks

The rows `cash_picture` reads, for all of the projects in two queries, so a page that draws many does not ask per
project. By the project of the entry, not by its center: a center holds a KPB, and a KPB serves many projects, so
the code of the center names no project.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `codes` | - | - |

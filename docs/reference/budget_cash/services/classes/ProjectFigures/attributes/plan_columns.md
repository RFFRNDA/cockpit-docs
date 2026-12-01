# plan_columns

January of this year to December of next, each year closed by its total.

## Definition

- **Type:** Attribute
- **Namespace:** `budget_cash.services`
- **Class:** `ProjectFigures`
- **Annotation:** `list[PlanColumn]`

```python
plan_columns: list[PlanColumn]
```

## Remarks

Needs before or after those two years, and the undated, get one column each, and only
when some material falls there, so a row's total is the sum of its columns outside the year totals.

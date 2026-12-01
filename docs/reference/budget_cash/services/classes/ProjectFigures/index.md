# ProjectFigures

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class ProjectFigures(groups: list[WbsGroup], project_bucket: AccountRow | None, rows: list[AccountRow], last_sync: object = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual](attributes/actual.md) | - |
| [adjustments](attributes/adjustments.md) | - |
| [budgeted](attributes/budgeted.md) | - |
| [cb](attributes/cb.md) | - |
| [committed](attributes/committed.md) | - |
| [eac](attributes/eac.md) | - |
| [etc](attributes/etc.md) | - |
| [etc_from_forecast](attributes/etc_from_forecast.md) | - |
| [etc_months](attributes/etc_months.md) | The cost to end of the project by month, earliest first and the unscheduled last. |
| [forecast_over](attributes/forecast_over.md) | - |
| [groups](attributes/groups.md) | - |
| [headroom](attributes/headroom.md) | - |
| [ipp](attributes/ipp.md) | - |
| [last_sync](attributes/last_sync.md) | - |
| [material_cb](attributes/material_cb.md) | - |
| [material_headroom](attributes/material_headroom.md) | - |
| [material_line_count](attributes/material_line_count.md) | - |
| [material_planned_t](attributes/material_planned_t.md) | - |
| [material_rows](attributes/material_rows.md) | - |
| [material_short_t](attributes/material_short_t.md) | - |
| [material_unfilled](attributes/material_unfilled.md) | - |
| [materials_weighed](attributes/materials_weighed.md) | - |
| [next_orders](attributes/next_orders.md) | Every material still short, PO due soonest first: overdue ones lead by being earliest, undated ones close. |
| [order_now](attributes/order_now.md) | - |
| [overcommitted](attributes/overcommitted.md) | - |
| [plan_columns](attributes/plan_columns.md) | January of this year to December of next, each year closed by its total. |
| [planned_by_month](attributes/planned_by_month.md) | - |
| [planned_total](attributes/planned_total.md) | - |
| [project_bucket](attributes/project_bucket.md) | - |
| [received_in_full](attributes/received_in_full.md) | - |
| [rows](attributes/rows.md) | - |
| [stages](attributes/stages.md) | `unreceived` split by the step each is at, in the order the steps happen, so the steps add up to the list. |
| [unallocated_committed](attributes/unallocated_committed.md) | - |
| [unallocated_pct](attributes/unallocated_pct.md) | - |
| [unreceived](attributes/unreceived.md) | Every material not yet all received, soonest due first: overdue ones lead by being earliest, undated ones close. |
| [vac](attributes/vac.md) | - |
| [without_materials](attributes/without_materials.md) | - |

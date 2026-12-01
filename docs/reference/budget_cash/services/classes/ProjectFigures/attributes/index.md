# Attributes (ProjectFigures)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual](actual.md) | - | - |
| [adjustments](adjustments.md) | - | - |
| [budgeted](budgeted.md) | - | - |
| [cb](cb.md) | - | - |
| [committed](committed.md) | - | - |
| [eac](eac.md) | - | - |
| [etc](etc.md) | - | - |
| [etc_from_forecast](etc_from_forecast.md) | - | - |
| [etc_months](etc_months.md) | `list[tuple[date \| None, Decimal]]` | The cost to end of the project by month, earliest first and the unscheduled last. |
| [forecast_over](forecast_over.md) | - | - |
| [groups](groups.md) | `list[WbsGroup]` | - |
| [headroom](headroom.md) | - | - |
| [ipp](ipp.md) | - | - |
| [last_sync](last_sync.md) | `object` | - |
| [material_cb](material_cb.md) | - | - |
| [material_headroom](material_headroom.md) | - | - |
| [material_line_count](material_line_count.md) | - | - |
| [material_planned_t](material_planned_t.md) | - | - |
| [material_rows](material_rows.md) | - | - |
| [material_short_t](material_short_t.md) | - | - |
| [material_unfilled](material_unfilled.md) | - | - |
| [materials_weighed](materials_weighed.md) | - | - |
| [next_orders](next_orders.md) | - | Every material still short, PO due soonest first: overdue ones lead by being earliest, undated ones close. |
| [order_now](order_now.md) | - | - |
| [overcommitted](overcommitted.md) | - | - |
| [plan_columns](plan_columns.md) | `list[PlanColumn]` | January of this year to December of next, each year closed by its total. |
| [planned_by_month](planned_by_month.md) | - | - |
| [planned_total](planned_total.md) | - | - |
| [project_bucket](project_bucket.md) | `AccountRow \| None` | - |
| [received_in_full](received_in_full.md) | - | - |
| [rows](rows.md) | `list[AccountRow]` | - |
| [stages](stages.md) | `list[StageGroup]` | `unreceived` split by the step each is at, in the order the steps happen, so the steps add up to the list. |
| [unallocated_committed](unallocated_committed.md) | - | - |
| [unallocated_pct](unallocated_pct.md) | - | - |
| [unreceived](unreceived.md) | - | Every material not yet all received, soonest due first: overdue ones lead by being earliest, undated ones close. |
| [vac](vac.md) | - | - |
| [without_materials](without_materials.md) | - | - |

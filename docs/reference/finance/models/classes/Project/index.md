# Project

A project, one row per project code: what the ERP says about it and what Treasury decided.

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class Project
```

## Remarks

Two kinds of column live here, and they have different owners.

* **ERP facts** (`name`, `state`, `is_active`, `segment`, `schedule_*`) are
  overwritten at every sync by `CashFlowLoader.sync_project_snapshots`. The
  ERP master holds several rows per code (revisions, template copies,
  archived rows); the sync stores the liveliest one. Nothing typed into these
  columns survives the next sync.
* **`is_main_project`** is Treasury's decision, written in the admin and never
  by the ETL. No ERP column can stand in for it: status, business segment
  and schedule end were each tried and none came near the list Treasury means.
`CashFlowEntry.cost_project` and `revenue_project` point here. A row that an
entry points at, or that is marked main, outlives its code in the ERP: the
sync keeps it with the last ERP facts it read, so the entries and the
decision do not lose their project when the ERP drops the code.

**No FK to `CenterData`.** A center is a KPB, and a KPB can serve many
projects, so a project and a center are not paired by a relation. Where a
code is both (the Excel import, the center list's scope), the two are compared
by `cashflow_rules.center_key` on both sides. `code` keeps the spelling the ERP
uses, while `CenterData.code` is canonical lower case.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | - |
| [is_active](attributes/is_active.md) | - |
| [is_main_project](attributes/is_main_project.md) | - |
| [name](attributes/name.md) | - |
| [objects](attributes/objects.md) | - |
| [schedule_end](attributes/schedule_end.md) | - |
| [schedule_start](attributes/schedule_start.md) | - |
| [segment](attributes/segment.md) | - |
| [state](attributes/state.md) | - |
| [synced_at](attributes/synced_at.md) | - |

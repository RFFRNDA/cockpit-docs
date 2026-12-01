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
| [code](attributes/code.md) | CharField kode unik proyek sebagaimana tercatat di ERP. |
| [is_active](attributes/is_active.md) | BooleanField nullable penanda status aktif proyek di ERP (`project_project.active`). |
| [is_main_project](attributes/is_main_project.md) | BooleanField keputusan Treasury yang menandai proyek termasuk daftar proyek utama. |
| [name](attributes/name.md) | TextField opsional nama proyek yang disinkronkan dari ERP. |
| [objects](attributes/objects.md) | Manager default `Project` berbasis `GuardedQuerySet`. |
| [schedule_end](attributes/schedule_end.md) | DateField opsional tanggal akhir jadwal proyek dari ERP (`ks_project_end`). |
| [schedule_start](attributes/schedule_start.md) | DateField opsional tanggal mulai jadwal proyek dari ERP (`ks_project_start`). |
| [segment](attributes/segment.md) | IntegerField opsional ID segmen produk proyek dari ERP (`product_kind_id`). |
| [state](attributes/state.md) | CharField opsional status siklus proyek di ERP (`project_project.state`). |
| [synced_at](attributes/synced_at.md) | DateTimeField (`auto_now=True`) waktu sinkronisasi terakhir data proyek dari ERP. |

# CostItem

One budget line of a project, tracked through the nodes of its workflow template.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class CostItem
```

## Remarks

Stored here: what was typed or picked for the item. Derived on read: the
planned step (from the dates and the template's weights), both progress
figures, and the stage (from the actual step's node). They used to be
columns refreshed by ``save()``, so editing a template went stale on every
item that was not saved again.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual](attributes/actual.md) | DecimalField total biaya aktual (`actual_quantity * cost_per_unit`) yang dihitung ulang saat `save()`. |
| [actual_progress](attributes/actual_progress.md) | Property persentase progres aktual berdasarkan bobot kumulatif hingga `actual_step`. |
| [actual_quantity](attributes/actual_quantity.md) | DecimalField kuantitas aktual yang telah terealisasi (default `0.00`). |
| [actual_step](attributes/actual_step.md) | ForeignKey opsional (`PROTECT`) ke `WorkflowNode` tahapan aktual terkini item biaya. |
| [cash_bridge_classification](attributes/cash_bridge_classification.md) | CharField pilihan klasifikasi arus kas (`inflow` atau `outflow`), otomatis diisi `'outflow'` bila kosong saat `save()`. |
| [cost_per_unit](attributes/cost_per_unit.md) | DecimalField biaya satuan per unit item anggaran (default `0.00`). |
| [name](attributes/name.md) | Property `_own_or_plan` yang membaca atau menulis `name_override` dengan fallback ke `purchasing_plan.material`. |
| [name_override](attributes/name_override.md) | CharField opsional nama item anggaran yang diketik langsung pada item (`db_column='name'`). |
| [pillar](attributes/pillar.md) | CharField pilihan `PillarType` untuk kategori pilar biaya item. |
| [pillar_class](attributes/pillar_class.md) | CharField opsional sub-klasifikasi di bawah pilar biaya (misalnya `MAIN_ENGINE`). |
| [pl_classification](attributes/pl_classification.md) | CharField pilihan klasifikasi laba rugi (`revenue`, `cogs`, `opex`, atau `interest`). |
| [planned](attributes/planned.md) | DecimalField total anggaran rencana (`quantity * cost_per_unit`) yang dihitung ulang saat `save()`. |
| [planned_progress](attributes/planned_progress.md) | Property persentase progres rencana saat ini berdasarkan bobot kumulatif hingga `planned_step`. |
| [planned_step](attributes/planned_step.md) | Property yang mengembalikan `planned_step_override` jika ada, atau node rencana hari ini via `planned_step_at`. |
| [planned_step_override](attributes/planned_step_override.md) | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` untuk menetapkan tahap rencana secara manual. |
| [procurement_start](attributes/procurement_start.md) | Property `_own_or_plan` yang membaca atau menulis `procurement_start_override` dengan fallback ke `purchasing_plan.procurement_start`. |
| [procurement_start_override](attributes/procurement_start_override.md) | DateField opsional tanggal mulai pengadaan pada item (`db_column='procurement_start'`). |
| [project](attributes/project.md) | ForeignKey (`CASCADE`) ke `pinishi.Project` pemilik item anggaran ini. |
| [purchasing_plan](attributes/purchasing_plan.md) | ForeignKey opsional (`SET_NULL`) ke `pinishi.PurchasingPlan` sebagai sumber nilai fallback item. |
| [quantity](attributes/quantity.md) | DecimalField kuantitas rencana item anggaran (default `1.00`). |
| [sequence_used_target_date](attributes/sequence_used_target_date.md) | Property `_own_or_plan` yang membaca atau menulis `sequence_used_target_date_override` dengan fallback ke rencana pembelian. |
| [sequence_used_target_date_override](attributes/sequence_used_target_date_override.md) | DateField opsional tanggal target pemakaian material yang ditetapkan pada item. |
| [sequence_used_target_event](attributes/sequence_used_target_event.md) | Property `_own_or_plan` yang membaca atau menulis `sequence_used_target_event_override` dengan fallback ke rencana pembelian. |
| [sequence_used_target_event_override](attributes/sequence_used_target_event_override.md) | CharField opsional nama event target pemakaian material yang ditetapkan pada item. |
| [stage](attributes/stage.md) | Property yang mengembalikan `actual_step.stage` atau nama node jika kosong, atau string kosong bila `actual_step` kosong. |
| [wbs_element](attributes/wbs_element.md) | ForeignKey opsional (`SET_NULL`) ke `WBSNode` tempat item anggaran ini ditautkan. |

## Methods

| Method | Description |
| :--- | :--- |
| [calculate_planned_progress_at_date](methods/calculate_planned_progress_at_date.md) | Menghitung persentase progres rencana kumulatif (0.0 sampai 100.0) pada `target_date` berdasarkan distribusi bobot node workflow. |
| [calculate_progress_from_milestones](methods/calculate_progress_from_milestones.md) | Cumulative weight up to ``target_step``. ``nodes``, when given, are the nodes of its workflow. |
| [get_milestone_for_progress](methods/get_milestone_for_progress.md) | Mengembalikan `WorkflowNode` terjauh yang bobot kumulatifnya tidak melebihi nilai `progress_pct`. |
| [get_or_create_workflow_instance](methods/get_or_create_workflow_instance.md) | Mengambil atau membuat `WorkflowInstance` untuk item biaya menggunakan `WorkflowTemplate` aktif yang sesuai. |
| [get_planned_dates](methods/get_planned_dates.md) | Mengembalikan pasangan tanggal `(start, target)` dari item, proyek induknya, atau tanggal fallback bawaan. |
| [initialize_planned_milestone_dates](methods/initialize_planned_milestone_dates.md) | Populates the planned_date column for all milestones related to this cost item's workflow using your existing cumulative weight distribution logic. |
| [planned_step_at](methods/planned_step_at.md) | The last node whose weight-spread planned date is on or before ``target_date``. |
| [read_progress](methods/read_progress.md) | ``{item.pk: (planned_step, planned_progress, actual_progress)}`` for many items. |
| [save](methods/save.md) | Menghitung `planned` dan `actual`, mengisi klasifikasi bawaan, menginisialisasi tanggal milestone, serta mencatat perubahan `actual_step`. |
| [workflow_nodes](methods/workflow_nodes.md) | Nodes of the active template this item follows, in sequence. |

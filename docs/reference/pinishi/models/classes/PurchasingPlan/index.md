# PurchasingPlan

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class PurchasingPlan
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [activities_in_order](attributes/activities_in_order.md) | Aktivitas batch ini menurut urutan dicatat. |
| [actual_start](attributes/actual_start.md) | - |
| [arrival](attributes/arrival.md) | Keadaan kedatangan batch, dibaca dari pengirimannya saja. |
| [arrived_late](attributes/arrived_late.md) | A shipment arrived after its own use date (`Shipment.used_date`); the purchasing Gantt's late actual bar. |
| [awaited_own_shipment](attributes/awaited_own_shipment.md) | `awaited_shipment` when its own use date, not the batch's, is the one the batch is due by; else None. |
| [awaited_shipment](attributes/awaited_shipment.md) | The shipment still on its way that is needed first, or None (no shipment, or every one arrived). |
| [batch_activities](attributes/batch_activities.md) | Steps shared by every shipment of this batch (no shipment chosen), in recorded order. |
| [chain_percent](attributes/chain_percent.md) | Posisi batch ini di sepanjang rantai, dalam persen. |
| [expedite](attributes/expedite.md) | - |
| [funding_progress](attributes/funding_progress.md) | - |
| [funding_received](attributes/funding_received.md) | - |
| [funding_status](attributes/funding_status.md) | - |
| [funding_target](attributes/funding_target.md) | - |
| [investment_project](attributes/investment_project.md) | - |
| [is_overdue](attributes/is_overdue.md) | Tanggal pakai yang ditunggu sudah lewat. |
| [lead_time](attributes/lead_time.md) | - |
| [lead_time_days](attributes/lead_time_days.md) | Lead time dalam hari, atau None kalau belum berbentuk angka. |
| [lead_time_display](attributes/lead_time_display.md) | Lead time yang terbaca orang, dari angka kalau ada. |
| [lead_time_started](attributes/lead_time_started.md) | Production or a later stage is recorded on the batch, or a shipment arrived, so the lead time runs. |
| [lead_time_unit](attributes/lead_time_unit.md) | - |
| [lead_time_value](attributes/lead_time_value.md) | - |
| [material](attributes/material.md) | - |
| [milestone](attributes/milestone.md) | - |
| [needs_expedite_highlight](attributes/needs_expedite_highlight.md) | Batch percepatan yang barangnya belum lengkap tiba. |
| [next_used_date](attributes/next_used_date.md) | When the goods still on the way are first needed, or None once every shipment arrived. |
| [open_issues](attributes/open_issues.md) | Isu register yang menunjuk batch ini dan belum ditutup. |
| [pic](attributes/pic.md) | - |
| [po_number](attributes/po_number.md) | - |
| [procurement_origin](attributes/procurement_origin.md) | - |
| [procurement_path](attributes/procurement_path.md) | Seluruh tahap pengadaan, berikut mana yang sudah punya catatan. |
| [procurement_start](attributes/procurement_start.md) | - |
| [project](attributes/project.md) | - |
| [seq](attributes/seq.md) | - |
| [sequence_used_target_date](attributes/sequence_used_target_date.md) | - |
| [sequence_used_target_event](attributes/sequence_used_target_event.md) | - |
| [shipment_groups](attributes/shipment_groups.md) | `(shipment, its own steps)` per shipment, read from the prefetched relations only. |
| [stage_issues](attributes/stage_issues.md) | Kendala yang tercatat pada tahap-tahap batch ini. |
| [stage_now](attributes/stage_now.md) | Nama tahap yang sedang berjalan, untuk dibaca tanpa memecahkan kode titik. |
| [stage_owner](attributes/stage_owner.md) | The team holding the stage running now (`STAGE_OWNER`), the one chased when the batch sits still; None when `stage_now` is. |
| [stages_complete](attributes/stages_complete.md) | Berapa tahap yang sudah ditandai tuntas, dari berapa yang tercatat. |
| [start_by](attributes/start_by.md) | The last day the lead time can start for the goods to arrive by `next_used_date`, or None. |
| [start_step](attributes/start_step.md) | The `BusinessProcess` stage that `start_by` is the deadline for, or None while there is no `start_by`. |
| [supplier](attributes/supplier.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |
| [days_late](methods/days_late.md) | The most a shipment not yet arrived is late by (`Shipment.days_late`), or the batch's own date while it has no shipment. Every reader of "late" goes through here, so the batch's late mark and the shipment card's "lewat tenggat" read one rule. |
| [projected_arrival](methods/projected_arrival.md) | Tanggal paling cepat barangnya bisa tiba selama lead time-nya belum berjalan, atau None. |
| [save](methods/save.md) | - |
| [shipment_path](methods/shipment_path.md) | Rantai tahap satu pengiriman batch ini. |
| [urgency_level](methods/urgency_level.md) | `UrgencyLevel` from how near `next_used_date` and `start_by` are, or None when neither is near. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

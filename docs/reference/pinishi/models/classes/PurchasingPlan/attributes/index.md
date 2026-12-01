# Attributes (PurchasingPlan)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [activities_in_order](activities_in_order.md) | - | Aktivitas batch ini menurut urutan dicatat. |
| [actual_start](actual_start.md) | - | - |
| [arrival](arrival.md) | - | Keadaan kedatangan batch, dibaca dari pengirimannya saja. |
| [arrived_late](arrived_late.md) | - | A shipment arrived after its own use date (`Shipment.used_date`); the purchasing Gantt's late actual bar. |
| [awaited_own_shipment](awaited_own_shipment.md) | - | `awaited_shipment` when its own use date, not the batch's, is the one the batch is due by; else None. |
| [awaited_shipment](awaited_shipment.md) | - | The shipment still on its way that is needed first, or None (no shipment, or every one arrived). |
| [batch_activities](batch_activities.md) | - | Steps shared by every shipment of this batch (no shipment chosen), in recorded order. |
| [chain_percent](chain_percent.md) | - | Posisi batch ini di sepanjang rantai, dalam persen. |
| [expedite](expedite.md) | - | - |
| [funding_progress](funding_progress.md) | - | - |
| [funding_received](funding_received.md) | - | - |
| [funding_status](funding_status.md) | - | - |
| [funding_target](funding_target.md) | - | - |
| [investment_project](investment_project.md) | - | - |
| [is_overdue](is_overdue.md) | - | Tanggal pakai yang ditunggu sudah lewat. |
| [lead_time](lead_time.md) | - | - |
| [lead_time_days](lead_time_days.md) | - | Lead time dalam hari, atau None kalau belum berbentuk angka. |
| [lead_time_display](lead_time_display.md) | - | Lead time yang terbaca orang, dari angka kalau ada. |
| [lead_time_started](lead_time_started.md) | - | Production or a later stage is recorded on the batch, or a shipment arrived, so the lead time runs. |
| [lead_time_unit](lead_time_unit.md) | - | - |
| [lead_time_value](lead_time_value.md) | - | - |
| [material](material.md) | - | - |
| [milestone](milestone.md) | - | - |
| [needs_expedite_highlight](needs_expedite_highlight.md) | - | Batch percepatan yang barangnya belum lengkap tiba. |
| [next_used_date](next_used_date.md) | - | When the goods still on the way are first needed, or None once every shipment arrived. |
| [open_issues](open_issues.md) | - | Isu register yang menunjuk batch ini dan belum ditutup. |
| [pic](pic.md) | - | - |
| [po_number](po_number.md) | - | - |
| [procurement_origin](procurement_origin.md) | - | - |
| [procurement_path](procurement_path.md) | - | Seluruh tahap pengadaan, berikut mana yang sudah punya catatan. |
| [procurement_start](procurement_start.md) | - | - |
| [project](project.md) | - | - |
| [seq](seq.md) | - | - |
| [sequence_used_target_date](sequence_used_target_date.md) | - | - |
| [sequence_used_target_event](sequence_used_target_event.md) | - | - |
| [shipment_groups](shipment_groups.md) | - | `(shipment, its own steps)` per shipment, read from the prefetched relations only. |
| [stage_issues](stage_issues.md) | - | Kendala yang tercatat pada tahap-tahap batch ini. |
| [stage_now](stage_now.md) | - | Nama tahap yang sedang berjalan, untuk dibaca tanpa memecahkan kode titik. |
| [stage_owner](stage_owner.md) | - | The team holding the stage running now (`STAGE_OWNER`), the one chased when the batch sits still; None when `stage_now` is. |
| [stages_complete](stages_complete.md) | - | Berapa tahap yang sudah ditandai tuntas, dari berapa yang tercatat. |
| [start_by](start_by.md) | - | The last day the lead time can start for the goods to arrive by `next_used_date`, or None. |
| [start_step](start_step.md) | - | The `BusinessProcess` stage that `start_by` is the deadline for, or None while there is no `start_by`. |
| [supplier](supplier.md) | - | - |

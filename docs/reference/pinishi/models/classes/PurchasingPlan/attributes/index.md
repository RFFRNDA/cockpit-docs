# Attributes (PurchasingPlan)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [activities_in_order](activities_in_order.md) | - | Aktivitas batch ini menurut urutan dicatat. |
| [actual_start](actual_start.md) | - | Tanggal dimulainya proses pengadaan secara aktual. |
| [arrival](arrival.md) | - | Keadaan kedatangan batch, dibaca dari pengirimannya saja. |
| [arrived_late](arrived_late.md) | - | A shipment arrived after its own use date (`Shipment.used_date`); the purchasing Gantt's late actual bar. |
| [awaited_own_shipment](awaited_own_shipment.md) | - | `awaited_shipment` when its own use date, not the batch's, is the one the batch is due by; else None. |
| [awaited_shipment](awaited_shipment.md) | - | The shipment still on its way that is needed first, or None (no shipment, or every one arrived). |
| [batch_activities](batch_activities.md) | - | Steps shared by every shipment of this batch (no shipment chosen), in recorded order. |
| [chain_percent](chain_percent.md) | - | Posisi batch ini di sepanjang rantai, dalam persen. |
| [expedite](expedite.md) | - | Penanda boolean (`Percepatan`) bahwa pengadaan batch material ini perlu diprioritaskan atau dipercepat. |
| [funding_progress](funding_progress.md) | - | Properti yang mengambil persentase progres pendanaan dari `investment_project` terkait, atau 0.0 bila tidak ada. |
| [funding_received](funding_received.md) | - | Properti yang mengambil nilai dana terkumpul dari `investment_project` terkait, atau 0.00 bila tidak ada. |
| [funding_status](funding_status.md) | - | Properti yang mengambil tahap pendanaan dari `investment_project` terkait, atau 'UNFUNDED' bila tidak ada. |
| [funding_target](funding_target.md) | - | Properti yang mengambil target dana dari `investment_project` terkait, atau 0.00 bila tidak ada. |
| [investment_project](investment_project.md) | - | Properti yang mencari objek `InvestmentProject` terkait melalui rantai PO hingga requirement batch ini, atau None bila tidak tersedia. |
| [is_overdue](is_overdue.md) | - | Tanggal pakai yang ditunggu sudah lewat. |
| [lead_time](lead_time.md) | - | Kolom teks lead time lama yang dipertahankan hanya bila belum berbentuk angka dan satuan terstruktur. |
| [lead_time_days](lead_time_days.md) | - | Lead time dalam hari, atau None kalau belum berbentuk angka. |
| [lead_time_display](lead_time_display.md) | - | Lead time yang terbaca orang, dari angka kalau ada. |
| [lead_time_started](lead_time_started.md) | - | Production or a later stage is recorded on the batch, or a shipment arrived, so the lead time runs. |
| [lead_time_unit](lead_time_unit.md) | - | Satuan waktu lead time terstruktur berdasarkan pilihan `LeadTimeUnit`. |
| [lead_time_value](lead_time_value.md) | - | Nilai angka durasi lead time terstruktur. |
| [material](material.md) | - | Nama material atau kelompok komponen pada batch pengadaan ini. |
| [milestone](milestone.md) | - | FK opsional ke milestone `TaskRegister` yang menunggu kedatangan batch material ini. |
| [needs_expedite_highlight](needs_expedite_highlight.md) | - | Batch percepatan yang barangnya belum lengkap tiba. |
| [next_used_date](next_used_date.md) | - | When the goods still on the way are first needed, or None once every shipment arrived. |
| [open_issues](open_issues.md) | - | Isu register yang menunjuk batch ini dan belum ditutup. |
| [pic](pic.md) | - | Divisi pemilik batch material berdasarkan pilihan `BatchOwner`. |
| [po_number](po_number.md) | - | Nomor Purchase Order (PO) yang boleh kosong sebelum PO diterbitkan. |
| [procurement_origin](procurement_origin.md) | - | Klasifikasi asal pengadaan (`LOCAL` atau `IMPORT`) berdasarkan `ProcurementOrigin`. |
| [procurement_path](procurement_path.md) | - | Seluruh tahap pengadaan, berikut mana yang sudah punya catatan. |
| [procurement_start](procurement_start.md) | - | Tanggal rencana dimulainya proses pengadaan material. |
| [project](project.md) | - | FK opsional ke `Project` pemilik rencana pengadaan batch material ini. |
| [seq](seq.md) | - | Nomor urut prioritas atau daftar batch material pada proyek. |
| [sequence_used_target_date](sequence_used_target_date.md) | - | Tanggal target material dibutuhkan oleh produksi. |
| [sequence_used_target_event](sequence_used_target_event.md) | - | Nama pekerjaan atau kejadian yang membutuhkan material ini. |
| [shipment_groups](shipment_groups.md) | - | `(shipment, its own steps)` per shipment, read from the prefetched relations only. |
| [stage_issues](stage_issues.md) | - | Kendala yang tercatat pada tahap-tahap batch ini. |
| [stage_now](stage_now.md) | - | Nama tahap yang sedang berjalan, untuk dibaca tanpa memecahkan kode titik. |
| [stage_owner](stage_owner.md) | - | The team holding the stage running now (`STAGE_OWNER`), the one chased when the batch sits still; None when `stage_now` is. |
| [stages_complete](stages_complete.md) | - | Berapa tahap yang sudah ditandai tuntas, dari berapa yang tercatat. |
| [start_by](start_by.md) | - | The last day the lead time can start for the goods to arrive by `next_used_date`, or None. |
| [start_step](start_step.md) | - | The `BusinessProcess` stage that `start_by` is the deadline for, or None while there is no `start_by`. |
| [supplier](supplier.md) | - | Nama teks bebas pemasok atau vendor untuk batch material ini. |

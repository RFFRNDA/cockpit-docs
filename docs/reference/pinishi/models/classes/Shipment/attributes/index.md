# Attributes (Shipment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_date](actual_date.md) | - | Tanggal aktual kedatangan pengiriman material di galangan PT PAL. |
| [chain_percent](chain_percent.md) | - | Properti yang menghitung persentase posisi progres rantai tahap pengiriman ini. |
| [has_arrived](has_arrived.md) | - | Properti boolean yang bernilai benar apabila `actual_date` sudah terisi. |
| [is_overdue](is_overdue.md) | - | Properti boolean yang menandakan pengiriman melewati tanggal pakai dan belum tiba. |
| [note](note.md) | - | Catatan tambahan opsional mengenai pengiriman ini. |
| [planned_date](planned_date.md) | - | Tanggal rencana perkiraan kedatangan (`ETA PAL`) pengiriman. |
| [procurement_path](procurement_path.md) | - | Properti yang memanggil `purchasing_plan.shipment_path(self)` untuk merangkai status seluruh tahap pengiriman ini. |
| [project_id](project_id.md) | - | Properti yang mengembalikan `project_id` dari `purchasing_plan` induknya. |
| [purchasing_plan](purchasing_plan.md) | - | FK ke batch `PurchasingPlan` yang memiliki pengiriman ini. |
| [seq](seq.md) | - | Nomor urut pengiriman di dalam satu batch material. |
| [stage_now](stage_now.md) | - | Properti yang mengembalikan label tahap `BusinessProcess` yang sedang berjalan pada pengiriman ini. |
| [use_label](use_label.md) | - | How the line under a batch target and the AI comparison name this shipment's own use date. |
| [used_date](used_date.md) | - | Properti yang mengembalikan `used_target_date` pengiriman, atau `sequence_used_target_date` milik batch bila kosong. |
| [used_target_date](used_target_date.md) | - | Tanggal target pemakaian khusus untuk pengiriman ini secara opsional. |

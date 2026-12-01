# Attributes (PurchaseOrderSchedule)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_date](actual_date.md) | - | Tanggal penyelesaian aktual tahap workflow PO yang bersifat opsional. |
| [planned_date](planned_date.md) | - | Tanggal target penyelesaian tahap workflow PO. |
| [po](po.md) | - | Relasi ForeignKey ke `PurchaseOrder` pemilik jadwal tahapan. |
| [remark](remark.md) | - | Catatan atau komentar terkait milestone jadwal tahap PO. |
| [stage_index](stage_index.md) | - | Indeks tahapan workflow pada jadwal yang dibatasi pada rentang `STAGES`. |
| [stage_name](stage_name.md) | - | Name of the stage this schedule is for, read from `stage_index` like `PurchaseOrder.stage`. |

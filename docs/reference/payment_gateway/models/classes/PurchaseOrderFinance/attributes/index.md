# Attributes (PurchaseOrderFinance)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approved_amount](approved_amount.md) | - | Nominal pembiayaan PO yang telah disetujui. |
| [created_at](created_at.md) | - | Waktu pembuatan pengajuan pembiayaan PO secara otomatis. |
| [credit_facility](credit_facility.md) | - | Relasi ForeignKey opsional ke CreditFacility yang menjadi sumber limit pembiayaan PO. |
| [po_amount](po_amount.md) | - | Nilai total Purchase Order yang dijadikan dasar pengajuan pembiayaan. |
| [po_number](po_number.md) | - | Nomor Purchase Order yang dibiayai. |
| [project](project.md) | - | Relasi ForeignKey ke Project yang terkait dengan Purchase Order. |
| [requested_finance_amount](requested_finance_amount.md) | - | Nominal pembiayaan PO yang diajukan oleh vendor. |
| [status](status.md) | - | Status pengajuan pembiayaan PO sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status pembiayaan PO mulai dari REQUESTED, APPROVED, DISBURSED, SETTLED, hingga REJECTED. |
| [vendor_name](vendor_name.md) | - | Nama vendor yang mengajukan pembiayaan PO. |

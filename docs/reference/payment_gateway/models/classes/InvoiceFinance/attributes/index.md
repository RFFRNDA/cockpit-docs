# Attributes (InvoiceFinance)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approved_amount](approved_amount.md) | - | Nominal pembiayaan invoice yang disetujui dari fasilitas kredit. |
| [created_at](created_at.md) | - | Waktu pembuatan pengajuan pembiayaan invoice secara otomatis. |
| [credit_facility](credit_facility.md) | - | Relasi ForeignKey opsional ke CreditFacility yang menanggung pembiayaan invoice. |
| [invoice](invoice.md) | - | Relasi ForeignKey ke Invoice yang diajukan untuk pembiayaan. |
| [requested_amount](requested_amount.md) | - | Nominal pembiayaan yang diminta atas invoice terkait. |
| [status](status.md) | - | Status pengajuan pembiayaan invoice sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status pembiayaan invoice mulai dari REQUESTED, APPROVED, DISBURSED, REPAID, hingga REJECTED. |

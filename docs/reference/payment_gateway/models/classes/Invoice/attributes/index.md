# Attributes (Invoice)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal nilai tagihan pada invoice. |
| [created_at](created_at.md) | - | Waktu pembuatan catatan invoice secara otomatis. |
| [due_date](due_date.md) | - | Tanggal jatuh tempo pembayaran invoice. |
| [invoice_number](invoice_number.md) | - | Nomor unik identifikasi invoice vendor. |
| [issue_date](issue_date.md) | - | Tanggal penerbitan invoice. |
| [project](project.md) | - | Relasi ForeignKey ke Project yang terkait dengan tagihan invoice. |
| [status](status.md) | - | Status pemrosesan invoice saat ini sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status invoice mulai dari DRAFT, SUBMITTED, APPROVED, PAID, hingga OVERDUE. |
| [vendor_name](vendor_name.md) | - | Nama vendor penerbit invoice. |

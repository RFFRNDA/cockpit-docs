# Attributes (ManualPayment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [created_at](created_at.md) | - | Timestamp saat catatan pembayaran manual ini dibuat. |
| [installment](installment.md) | - | Relasi one-to-one ke `Installment` yang dicatat sudah dibayar di luar ERP. |
| [note](note.md) | - | Catatan keterangan opsional untuk pembayaran manual di luar ERP. |
| [paid_on](paid_on.md) | - | Tanggal pembayaran aktual dilakukan menurut pencatatan Treasury. |
| [recorded_by](recorded_by.md) | - | Relasi foreign key ke pengguna Treasury yang mencatat pembayaran manual. |

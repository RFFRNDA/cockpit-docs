# Attributes (MilestonePayment)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | - | Nominal dana yang dialokasikan untuk pembayaran milestone. |
| [created_at](created_at.md) | - | Timestamp waktu pembuatan catatan milestone pembayaran secara otomatis. |
| [escrow_account](escrow_account.md) | - | Relasi ForeignKey ke `EscrowAccount` yang menanggung pembayaran milestone. |
| [milestone_name](milestone_name.md) | - | Nama label milestone pembayaran. |
| [package](package.md) | - | Relasi ForeignKey opsional ke `investment_marketplace.models.Package` yang dibayar oleh milestone ini dengan perilaku `SET_NULL`. |
| [status](status.md) | - | Status proses verifikasi dan pencairan milestone berdasarkan `STATUS_CHOICES` dengan nilai bawaan 'PENDING'. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status pembayaran milestone (`PENDING`, `VERIFIED`, `APPROVED`, `DISBURSED`, `REJECTED`). |
| [task_register](task_register.md) | - | Relasi ForeignKey opsional ke `pinishi.models.TaskRegister` terkait dengan perilaku `SET_NULL`. |
| [updated_at](updated_at.md) | - | Timestamp waktu pembaruan terakhir data milestone pembayaran secara otomatis. |

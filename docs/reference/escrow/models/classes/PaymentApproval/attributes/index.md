# Attributes (PaymentApproval)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approved_at](approved_at.md) | - | Timestamp waktu pencatatan persetujuan secara otomatis. |
| [approved_by](approved_by.md) | - | Relasi ForeignKey ke user autentikasi (`AUTH_USER_MODEL`) yang menyetujui pembayaran milestone. |
| [comments](comments.md) | - | Catatan atau komentar opsional dari pihak yang menyetujui pembayaran. |
| [milestone_payment](milestone_payment.md) | - | Relasi ForeignKey ke `MilestonePayment` yang disetujui. |

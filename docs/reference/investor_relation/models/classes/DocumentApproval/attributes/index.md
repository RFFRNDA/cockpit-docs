# Attributes (DocumentApproval)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [approved_at](approved_at.md) | - | Waktu pencatatan proses persetujuan dokumen secara otomatis. |
| [approved_by](approved_by.md) | - | Relasi ForeignKey opsional ke akun pengguna yang menyetujui atau menolak dokumen. |
| [comments](comments.md) | - | Komentar atau catatan opsional dari peninjau atas dokumen. |
| [document](document.md) | - | Relasi ForeignKey ke InvestmentDocument yang ditinjau. |
| [status](status.md) | - | Status keputusan persetujuan dokumen sesuai pilihan pada STATUS_CHOICES. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status persetujuan dokumen yaitu PENDING, APPROVED, dan REJECTED. |

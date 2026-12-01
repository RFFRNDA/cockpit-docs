# Attributes (DocumentAuditTrail)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [action](action.md) | - | Jenis tindakan yang dilakukan terhadap dokumen sesuai pilihan pada ACTION_CHOICES. |
| [ACTION_CHOICES](ACTION_CHOICES.md) | - | Daftar pilihan jenis aksi audit dokumen meliputi UPLOAD, VERSION_UPLOAD, VIEW, APPROVE, dan REJECT. |
| [details](details.md) | - | Keterangan singkat opsional mengenai detail aktivitas audit. |
| [document](document.md) | - | Relasi ForeignKey ke InvestmentDocument yang dikenai aktivitas audit. |
| [timestamp](timestamp.md) | - | Waktu terjadinya aktivitas audit yang dicatat otomatis. |
| [user](user.md) | - | Relasi ForeignKey opsional ke akun pengguna yang melakukan aktivitas audit. |

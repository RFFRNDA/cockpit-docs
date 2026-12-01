# Attributes (Document)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [file](file.md) | - | Berkas dokumen PDF yang diunggah dan divalidasi dengan `validate_document`. |
| [id](id.md) | - | ID pengajuan unik sebagai primary key catatan dokumen impor. |
| [po](po.md) | - | Relasi ForeignKey ke `PurchaseOrder` yang dirujuk dokumen ini. |
| [status](status.md) | - | Status verifikasi dokumen sesuai `STATUS_CHOICES` dengan bawaan `'Checking'`. |
| [STATUS_CHOICES](STATUS_CHOICES.md) | - | Daftar pilihan status pemeriksaan dokumen kepatuhan impor. |
| [type](type.md) | - | Jenis dokumen impor seperti Commercial Invoice. |

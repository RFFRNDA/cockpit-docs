# Document

Document Control Model (Module 5).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class Document
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [file](attributes/file.md) | Berkas dokumen PDF yang diunggah dan divalidasi dengan `validate_document`. |
| [id](attributes/id.md) | ID pengajuan unik sebagai primary key catatan dokumen impor. |
| [po](attributes/po.md) | Relasi ForeignKey ke `PurchaseOrder` yang dirujuk dokumen ini. |
| [status](attributes/status.md) | Status verifikasi dokumen sesuai `STATUS_CHOICES` dengan bawaan `'Checking'`. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status pemeriksaan dokumen kepatuhan impor. |
| [type](attributes/type.md) | Jenis dokumen impor seperti Commercial Invoice. |

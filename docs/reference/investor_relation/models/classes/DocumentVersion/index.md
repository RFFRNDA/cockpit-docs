# DocumentVersion

Model versi berkas untuk InvestmentDocument dengan nomor versi unik per dokumen.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.Model`

```python
class DocumentVersion
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [document](attributes/document.md) | Relasi ForeignKey ke InvestmentDocument induk pemilik versi. |
| [file](attributes/file.md) | Berkas dokumen untuk versi tertentu yang divalidasi dengan validate_document. |
| [uploaded_at](attributes/uploaded_at.md) | Waktu pengunggahan versi dokumen secara otomatis. |
| [version_number](attributes/version_number.md) | Nomor urut versi dokumen yang bersifat unik untuk setiap InvestmentDocument. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

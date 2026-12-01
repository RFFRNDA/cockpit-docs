# InvestmentDocument

Model dokumen investasi pada Digital Data Room yang terikat ke suatu Project dan dikelompokkan berdasarkan kategori.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.Model`

```python
class InvestmentDocument
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ai_summary](attributes/ai_summary.md) | Ringkasan otomatis dokumen yang dihasilkan AI dan bersifat opsional. |
| [category](attributes/category.md) | Kategori dokumen investasi sesuai pilihan pada CATEGORY_CHOICES. |
| [CATEGORY_CHOICES](attributes/CATEGORY_CHOICES.md) | Daftar pilihan kategori dokumen investasi mulai dari CONTRACT hingga SEA_TRIAL. |
| [file](attributes/file.md) | Berkas dokumen investasi yang diunggah dan divalidasi dengan validate_document. |
| [project](attributes/project.md) | Relasi ForeignKey ke Project pemilik dokumen investasi. |
| [title](attributes/title.md) | Judul dokumen investasi. |
| [uploaded_at](attributes/uploaded_at.md) | Waktu pengunggahan dokumen secara otomatis. |

# Announcement

Model pengumuman resmi untuk Investor mencakup pembaruan proyek, laporan keuangan, RUPS (AGM), dan kepatuhan regulasi.

## Definition

- **Type:** Class
- **Namespace:** `investor_relation.models`
- **Bases:** `models.Model`

```python
class Announcement
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [category](attributes/category.md) | Kategori pengumuman sesuai pilihan pada CATEGORY_CHOICES. |
| [CATEGORY_CHOICES](attributes/CATEGORY_CHOICES.md) | Daftar pilihan kategori pengumuman yaitu PROJECT_UPDATE, FINANCIAL, AGM, dan REGULATORY. |
| [content](attributes/content.md) | Isi teks lengkap pengumuman. |
| [published_date](attributes/published_date.md) | Waktu publikasi pengumuman yang dicatat otomatis saat dibuat. |
| [title](attributes/title.md) | Judul pengumuman untuk investor. |

# RelatedDocument

Model dokumen terkait proyek yang diunggah langsung ke proyek dan dipakai pada tab MoM.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `FileNamesMixin`, `models.Model`

```python
class RelatedDocument
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu unggah dokumen yang diisi otomatis saat baris dibuat. |
| [file](attributes/file.md) | Berkas dokumen yang diunggah ke folder `pinishi_documents/` dengan validasi dokumen. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik dokumen. |
| [summary](attributes/summary.md) | Ringkasan atau deskripsi dokumen secara opsional. |
| [title](attributes/title.md) | Judul dokumen terkait proyek. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir dokumen yang diisi otomatis saat disimpan. |

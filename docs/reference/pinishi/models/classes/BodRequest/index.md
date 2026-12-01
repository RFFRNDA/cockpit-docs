# BodRequest

Model permintaan keputusan kepada BoD pada suatu proyek beserta status penyelesaiannya.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `ResolvedRequest`, `models.Model`

```python
class BodRequest
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [category](attributes/category.md) | Kategori permintaan BoD, misalnya Tata Kelola atau Finansial. |
| [description](attributes/description.md) | Uraian latar belakang dan detail permintaan keputusan kepada BoD. |
| [is_resolved](attributes/is_resolved.md) | Penanda boolean apakah permintaan BoD sudah selesai ditindaklanjuti. |
| [NOT_SUBMITTED](attributes/NOT_SUBMITTED.md) | Nilai status awal ('Not Submitted') untuk permintaan BoD baru sebelum diajukan. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik permintaan BoD ini. |
| [req_number](attributes/req_number.md) | Nomor identifikasi permintaan BoD, misalnya 'Req #001'. |
| [status](attributes/status.md) | Catatan posisi alur persetujuan permintaan BoD selama belum selesai. |
| [target_date](attributes/target_date.md) | Tanggal target dibutuhkannya keputusan dari BoD. |
| [title](attributes/title.md) | Judul singkat permintaan yang diajukan kepada BoD. |

# BodRequest

Model permintaan keputusan kepada BoD pada proyek Localization beserta status alur persetujuannya.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `ResolvedRequest`, `models.Model`

```python
class BodRequest
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [category](attributes/category.md) | Kategori permintaan BoD, misalnya Tata Kelola atau Finansial. |
| [description](attributes/description.md) | Uraian lengkap latar belakang dan keputusan yang diminta dari BoD. |
| [is_resolved](attributes/is_resolved.md) | Penanda boolean apakah permintaan BoD telah selesai ditindaklanjuti. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik permintaan BoD. |
| [req_number](attributes/req_number.md) | Nomor identifikasi permintaan BoD, misalnya 'Req #001'. |
| [STARTING_STATUS](attributes/STARTING_STATUS.md) | Nilai status awal ('Not Submitted') yang ditetapkan view saat membuat permintaan BoD baru. |
| [status](attributes/status.md) | Catatan posisi alur persetujuan permintaan selama belum selesai. |
| [target_date](attributes/target_date.md) | Tanggal target dibutuhkannya keputusan dari BoD. |
| [title](attributes/title.md) | Judul singkat permintaan kepada BoD. |

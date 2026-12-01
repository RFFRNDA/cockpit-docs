# BodRequest

Model permintaan persetujuan atau keputusan kepada Board of Directors (BoD) yang terkait dengan proyek Marketing.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `ResolvedRequest`, `models.Model`

```python
class BodRequest
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [category](attributes/category.md) | Kategori permintaan BoD seperti Tata Kelola atau Finansial. |
| [description](attributes/description.md) | Penjelasan rinci mengenai permintaan persetujuan ke BoD. |
| [is_resolved](attributes/is_resolved.md) | Penanda boolean apakah permintaan BoD sudah diselesaikan. |
| [project](attributes/project.md) | Relasi opsional ke Project pemilik permintaan BoD. |
| [req_number](attributes/req_number.md) | Nomor referensi permintaan BoD. |
| [STARTING_STATUS](attributes/STARTING_STATUS.md) | Konstanta status awal ('Not Submitted') yang diberikan saat permintaan BoD baru dibuat. |
| [status](attributes/status.md) | Teks posisi status permintaan BoD selama masih terbuka. |
| [target_date](attributes/target_date.md) | Tanggal target penyelesaian permintaan BoD. |
| [title](attributes/title.md) | Judul singkat permintaan BoD. |

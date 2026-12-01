# MoM

Model catatan rapat (`Minutes of Meeting`) pada aplikasi Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class MoM
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [attendance](attributes/attendance.md) | Daftar peserta atau pihak yang menghadiri rapat. |
| [created_at](attributes/created_at.md) | Waktu pembuatan catatan MoM yang diisi otomatis saat dibuat. |
| [date](attributes/date.md) | Tanggal pelaksanaan rapat. |
| [location](attributes/location.md) | Lokasi pelaksanaan rapat. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik MoM. |
| [title](attributes/title.md) | Judul rapat atau catatan MoM. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir MoM yang diisi otomatis saat disimpan. |

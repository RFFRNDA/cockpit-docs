# Obstacle

Model kendala atau isu proyek pada aplikasi Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class Obstacle
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action_description](attributes/action_description.md) | Uraian tindakan penanganan yang telah diambil. |
| [how_mitigasi](attributes/how_mitigasi.md) | Rencana mitigasi atau penyelesaian kendala. |
| [how_much_cost_risk](attributes/how_much_cost_risk.md) | Perkiraan risiko biaya akibat kendala. |
| [is_resolved](attributes/is_resolved.md) | Penanda boolean apakah kendala sudah diselesaikan. |
| [pic](attributes/pic.md) | FK opsional ke `Pic` apabila penanggung jawabnya berupa tim, divisi, atau pihak tanpa akun. |
| [pic_label](attributes/pic_label.md) | Properti yang mengembalikan label PIC terbaca melalui helper `pic_label(self)`. |
| [pic_user](attributes/pic_user.md) | FK opsional ke akun pengguna yang bertanggung jawab atas kendala. |
| [project](attributes/project.md) | FK opsional ke `Project` pemilik kendala. |
| [what_isu](attributes/what_isu.md) | Ringkasan masalah atau kendala yang terjadi (`What`). |
| [when_dampak](attributes/when_dampak.md) | Waktu atau keterangan kapan dampak kendala terjadi (`When`). |
| [where_lokasi](attributes/where_lokasi.md) | Lokasi terjadinya kendala (`Where`). |
| [why_akar_masalah](attributes/why_akar_masalah.md) | Penjelasan akar penyebab kendala (`Why`). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` dengan `CheckConstraint` agar kolom `pic` dan `pic_user` tidak terisi bersamaan. |

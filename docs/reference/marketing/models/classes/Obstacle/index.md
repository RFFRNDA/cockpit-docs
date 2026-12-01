# Obstacle

Model kendala atau isu proyek Marketing beserta akar masalah, PIC, dampak, mitigasi, risiko biaya, dan status penyelesaiannya.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `IssueThreads`, `models.Model`

```python
class Obstacle
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action_description](attributes/action_description.md) | Deskripsi tindakan lanjutan untuk menangani kendala. |
| [how_mitigasi](attributes/how_mitigasi.md) | Rencana atau langkah mitigasi untuk mengatasi kendala. |
| [how_much_cost_risk](attributes/how_much_cost_risk.md) | Estimasi dampak atau risiko biaya dari kendala. |
| [is_resolved](attributes/is_resolved.md) | Penanda boolean apakah kendala sudah diselesaikan. |
| [pic](attributes/pic.md) | Relasi opsional ke tabel Pic bagi penanggung jawab kendala tanpa akun. |
| [pic_label](attributes/pic_label.md) | Properti yang mengembalikan label nama PIC kendala dari akun pengguna atau entri Pic terkait. |
| [pic_user](attributes/pic_user.md) | Relasi opsional ke akun pengguna penanggung jawab kendala. |
| [project](attributes/project.md) | Relasi opsional ke Project tempat kendala tercatat. |
| [what_isu](attributes/what_isu.md) | Ringkasan pokok permasalahan atau isu kendala. |
| [when_dampak](attributes/when_dampak.md) | Keterangan waktu terjadinya dampak dari kendala. |
| [where_lokasi](attributes/where_lokasi.md) | Lokasi terjadinya kendala. |
| [why_akar_masalah](attributes/why_akar_masalah.md) | Uraian akar masalah penyebab kendala. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata Obstacle yang menegakkan CheckConstraint agar hanya salah satu dari pic atau pic_user yang terisi. |

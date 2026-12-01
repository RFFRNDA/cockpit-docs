# ObstacleComment

A comment on an issue, from the team or from the BoD.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class ObstacleComment
```

## Remarks

Both threads were rows of two tables (this one and `BodComment`) that the
feed merged anyway; 0052 moved the BoD ones here under `channel`.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | FK opsional ke akun pengguna penulis komentar. |
| [channel](attributes/channel.md) | Kanal komentar (`TEAM` atau `BOD`) berdasarkan `ObstacleComment.Channel`. |
| [comment](attributes/comment.md) | Isi teks komentar pada isu. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar yang diisi otomatis saat baris dibuat. |
| [obstacle](attributes/obstacle.md) | FK ke `Obstacle` yang dikomentari. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan `project_id` dari `obstacle` induknya. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir komentar yang diisi otomatis saat disimpan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Channel` | Pilihan `TextChoices` untuk kanal utas komentar isu (`Tim` atau `BoD`). |

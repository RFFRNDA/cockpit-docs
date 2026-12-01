# ObstacleComment

A comment on an issue, from the team or from the BoD (`channel`), in the same shape as pinishi's.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class ObstacleComment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | Relasi opsional ke pengguna penulis komentar. |
| [channel](attributes/channel.md) | Kanal komentar isu untuk membedakan diskusi tim ('team') dan komentar BoD ('bod'). |
| [comment](attributes/comment.md) | Isi teks komentar pada kendala. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar secara otomatis. |
| [obstacle](attributes/obstacle.md) | Relasi ForeignKey ke Obstacle yang dikomentari. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan ID proyek dari Obstacle terkait. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir komentar secara otomatis. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Channel` | Kelas TextChoices yang mendefinisikan pilihan kanal komentar TEAM ('team') dan BOD ('bod'). |
| `Meta` | Konfigurasi metadata ObstacleComment dengan urutan kronologis naik berdasarkan created_at. |

# BodComment

A BoD comment on exactly one issue or one request (CHECK below).

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class BodComment
```

## Remarks

Both parents CASCADE, so a comment loses its parent only by being written
without one; the comment form refuses that, and 0017 removed the rows
that already had none or two.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bod_request](attributes/bod_request.md) | FK opsional ke `BodRequest` yang dikomentari oleh BoD. |
| [comment](attributes/comment.md) | Isi teks komentar dari BoD. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar yang diisi otomatis saat baris dibuat. |
| [obstacle](attributes/obstacle.md) | FK opsional ke `Obstacle` yang dikomentari oleh BoD. |
| [project_id](attributes/project_id.md) | Project tempat komentar ini tampil, dibaca dari induknya. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan komentar terakhir yang diisi otomatis saat disimpan. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `Meta` dengan `CheckConstraint` agar setiap komentar BoD menunjuk tepat satu induk antara `obstacle` atau `bod_request`. |

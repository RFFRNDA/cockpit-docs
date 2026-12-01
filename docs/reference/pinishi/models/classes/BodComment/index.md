# BodComment

A BoD comment on a request to the BoD.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class BodComment
```

## Remarks

BoD comments on an issue live in `ObstacleComment` (channel BoD), next to
the team's: one table per thing commented on, so no row can point at two
parents or none.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | FK opsional ke akun pengguna penulis komentar BoD. |
| [bod_request](attributes/bod_request.md) | FK ke permintaan BoD (`BodRequest`) yang dikomentari. |
| [comment](attributes/comment.md) | Isi teks komentar dari BoD. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar yang diisi otomatis saat baris dibuat. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan `project_id` dari `bod_request` induknya. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan komentar terakhir yang diisi otomatis saat baris disimpan. |

# BodComment

A BoD comment on a request to the BoD.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class BodComment
```

## Remarks

BoD comments on an issue are `ObstacleComment` rows on the BoD channel
(0012 moved them there): one table per thing commented on, so no row can
point at two parents or none.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [bod_request](attributes/bod_request.md) | Relasi ForeignKey ke BodRequest tempat komentar BoD ini diberikan. |
| [comment](attributes/comment.md) | Isi teks komentar BoD terhadap permintaan terkait. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar secara otomatis. |
| [project_id](attributes/project_id.md) | Properti yang mengembalikan ID proyek dari BodRequest terkait. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir komentar secara otomatis. |

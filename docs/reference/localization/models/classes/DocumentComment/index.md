# DocumentComment

Model komentar pengguna pada sebuah `RelatedDocument`.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class DocumentComment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [comment](attributes/comment.md) | Isi teks komentar terhadap dokumen. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar yang diisi otomatis saat dibuat. |
| [document](attributes/document.md) | FK ke `RelatedDocument` yang dikomentari. |

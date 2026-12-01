# DocumentComment

Model komentar pada dokumen terkait (RelatedDocument) proyek Marketing.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class DocumentComment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [comment](attributes/comment.md) | Isi teks komentar pada dokumen terkait. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar dokumen secara otomatis. |
| [document](attributes/document.md) | Relasi ForeignKey ke RelatedDocument yang dikomentari. |

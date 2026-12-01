# CommentReply

Model balasan terhadap satu CeoComment.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.models`
- **Bases:** `models.Model`

```python
class CommentReply
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | Relasi ke pengguna yang menulis balasan komentar. |
| [ceo_comment](attributes/ceo_comment.md) | Relasi ke CeoComment yang dibalas. |
| [created_at](attributes/created_at.md) | Waktu pembuatan balasan yang diisi otomatis saat dibuat. |
| [reply](attributes/reply.md) | Isi teks balasan komentar. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir balasan yang diperbarui otomatis saat disimpan. |

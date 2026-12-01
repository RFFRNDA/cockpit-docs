# CeoComment

Model komentar CEO terhadap satu elemen arah strategis.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.models`
- **Bases:** `models.Model`

```python
class CeoComment
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | Relasi ke pengguna yang menulis komentar CEO. |
| [comment](attributes/comment.md) | Isi teks komentar CEO. |
| [created_at](attributes/created_at.md) | Waktu pembuatan komentar yang diisi otomatis saat dibuat. |
| [element](attributes/element.md) | Relasi ke StrategicDirection yang dikomentari. |
| [updated_at](attributes/updated_at.md) | Waktu pembaruan terakhir komentar yang diperbarui otomatis saat disimpan. |

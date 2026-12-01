# ProjectDiscussionMessage

Obrolan tim satu project di kartu Diskusi dashboard.

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `models.Model`

```python
class ProjectDiscussionMessage
```

## Remarks

Salinan `pinishi.ProjectDiscussionMessage`. Penulis FK, bukan teks: yang
boleh ubah/hapus ditentukan dari penulisnya, dan username yang berganti
tidak boleh memindahkan pesan lama ke orang lain.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [author](attributes/author.md) | Relasi opsional ke pengguna penulis pesan diskusi. |
| [created_at](attributes/created_at.md) | Waktu pengiriman pesan diskusi secara otomatis. |
| [edited_at](attributes/edited_at.md) | Waktu terakhir pesan diskusi disunting, atau null jika belum pernah diubah. |
| [message](attributes/message.md) | Isi teks pesan obrolan diskusi proyek. |
| [project](attributes/project.md) | Relasi ForeignKey ke Project tempat pesan diskusi dikirim. |

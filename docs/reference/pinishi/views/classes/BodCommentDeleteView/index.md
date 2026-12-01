# BodCommentDeleteView

Hapus komentar, pulang ke project tempat komentarnya tampil.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `DeleteView`

```python
class BodCommentDeleteView
```

## Remarks

Tujuannya tidak boleh dibaca dari `Referer`. Halaman konfirmasi tersendiri
(GET) masih bisa dibuka, dan tombol "Ya, Hapus" di sana
mem-POST ke alamat halaman konfirmasi itu juga -- jadi `Referer` menunjuk
halaman yang, begitu komentarnya terhapus, membalas 404. Lihat
md_files/design/13-tujuan-sesudah-simpan.md §3.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | - |
| [tab_tujuan](attributes/tab_tujuan.md) | - |
| [template_name](attributes/template_name.md) | - |

# BodCommentDeleteView

Hapus komentar, pulang ke project tempat komentarnya tampil.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `DeleteView`

```python
class BodCommentDeleteView
```

## Remarks

Tujuannya tidak boleh dibaca dari `Referer`. Tautan hapus di issue tracker
membuka halaman konfirmasi tersendiri, dan tombol "Ya, Hapus" di sana
mem-POST ke alamat halaman konfirmasi itu juga -- jadi `Referer` menunjuk
halaman yang, begitu komentarnya terhapus, membalas 404. Lihat
md_files/design/13-tujuan-sesudah-simpan.md §3.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [model](attributes/model.md) | Menentukan model BodComment yang akan dihapus oleh view ini. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah hapus ke 'approvals'. |
| [template_name](attributes/template_name.md) | Menentukan template konfirmasi penghapusan 'marketing/generic_confirm_delete.html'. |

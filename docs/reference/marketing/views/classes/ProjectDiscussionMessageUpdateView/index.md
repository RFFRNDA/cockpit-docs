# ProjectDiscussionMessageUpdateView

View berbasis UpdateView dan DiskusiPenulisSaja untuk menyunting pesan diskusi proyek milik penulis sendiri.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `DiskusiPenulisSaja`, `UpdateView`

```python
class ProjectDiscussionMessageUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas ProjectDiscussionMessageForm untuk penyuntingan pesan diskusi. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi timestamp edited_at dengan waktu sekarang apabila field message mengalami perubahan sebelum menyimpan form. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Pesan Diskusi' ke context template. |

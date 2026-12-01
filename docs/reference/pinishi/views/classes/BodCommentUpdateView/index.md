# BodCommentUpdateView

View berbasis kelas untuk mengubah `BodComment` dengan pembatasan akses `AuthorOrModerator`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `UpdateView`

```python
class BodCommentUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form yang digunakan, yaitu `BodCommentForm`. |
| [model](attributes/model.md) | Model target yang diubah, yaitu `BodComment`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah pembaruan komentar ('approvals'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Komentar BoD' ke konteks template. |

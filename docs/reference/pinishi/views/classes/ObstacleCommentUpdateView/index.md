# ObstacleCommentUpdateView

View berbasis kelas untuk mengubah `ObstacleComment` dengan pembatasan akses `AuthorOrModerator`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `AuthorOrModerator`, `PulangKeProjectTerkait`, `UpdateView`

```python
class ObstacleCommentUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form komentar isu (`ObstacleCommentForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `ObstacleComment`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('issues'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Komentar Isu' ke konteks template. |

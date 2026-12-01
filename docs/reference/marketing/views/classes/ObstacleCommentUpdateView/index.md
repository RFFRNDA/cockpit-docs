# ObstacleCommentUpdateView

View berbasis UpdateView dan ObstacleCommentPenulisSaja untuk menyunting komentar diskusi kendala milik penulis sendiri.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `ObstacleCommentPenulisSaja`, `UpdateView`

```python
class ObstacleCommentUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas ObstacleCommentForm untuk penyuntingan komentar diskusi kendala. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Komentar Diskusi' ke context template. |

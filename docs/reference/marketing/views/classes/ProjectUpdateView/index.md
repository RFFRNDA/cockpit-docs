# ProjectUpdateView

View CRUD berbasis UpdateView untuk memperbarui Project dan kembali ke dashboard proyek tersebut.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectIni`, `UpdateView`

```python
class ProjectUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas ProjectForm untuk pembaruan data proyek. |
| [model](attributes/model.md) | Menentukan model Project untuk view pembaruan. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Project' ke context template. |

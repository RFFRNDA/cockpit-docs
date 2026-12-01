# ProjectCreateView

View CRUD berbasis CreateView untuk membuat Project baru dan mengarahkan ke dashboard proyek tersebut.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectIni`, `CreateView`

```python
class ProjectCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas ProjectCreateForm untuk pembuatan data proyek. |
| [model](attributes/model.md) | Menentukan model Project untuk view pembuatan. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Project' ke context template. |

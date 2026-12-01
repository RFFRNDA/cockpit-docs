# ProjectCreateView

View berbasis kelas untuk membuat data `Project` baru di Pinishi.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectIni`, `CreateView`

```python
class ProjectCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan proyek (`ProjectCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `Project`. |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Project' ke konteks template. |

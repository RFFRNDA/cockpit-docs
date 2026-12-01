# ProjectCreateView

View berbasis kelas untuk membuat proyek baru (`Project`) di Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectIni`, `CreateView`

```python
class ProjectCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan proyek (`ProjectCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `Project`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Project' ke konteks template. |

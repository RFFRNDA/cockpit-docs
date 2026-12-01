# ProjectUpdateView

View berbasis kelas untuk mengubah data `Project` di Pinishi.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectIni`, `UpdateView`

```python
class ProjectUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan proyek (`ProjectForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `Project`. |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Project' ke konteks template. |

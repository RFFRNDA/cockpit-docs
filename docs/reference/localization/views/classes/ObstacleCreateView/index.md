# ObstacleCreateView

View berbasis kelas untuk mencatat kendala (`Obstacle`) baru di Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class ObstacleCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan isu (`ObstacleCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `Obstacle`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Obstacle' ke konteks template. |
| [get_form](methods/get_form.md) | Mengubah widget field `project` menjadi `HiddenInput` apabila `?project_id=` diberikan. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal field `project` dari query parameter `?project_id=` bila dikirim. |

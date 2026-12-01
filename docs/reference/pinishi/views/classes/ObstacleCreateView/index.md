# ObstacleCreateView

View berbasis kelas untuk mencatat kendala (`Obstacle`) baru dengan opsi proyek, batch, dan tahap yang dipersempit.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `FormIsuTersempit`, `PulangKeProjectTerkait`, `CreateView`

```python
class ObstacleCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan isu (`ObstacleCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `Obstacle`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('issues'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Obstacle' ke konteks template. |

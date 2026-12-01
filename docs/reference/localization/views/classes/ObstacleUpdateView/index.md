# ObstacleUpdateView

View berbasis kelas untuk mengubah `Obstacle`.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class ObstacleUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan isu (`ObstacleForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `Obstacle`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Obstacle' ke konteks template. |

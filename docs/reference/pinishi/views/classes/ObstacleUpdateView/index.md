# ObstacleUpdateView

View berbasis kelas untuk mengubah data `Obstacle`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `FormIsuTersempit`, `PulangKeProjectTerkait`, `UpdateView`

```python
class ObstacleUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan isu (`ObstacleForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `Obstacle`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('issues'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Obstacle' ke konteks template. |

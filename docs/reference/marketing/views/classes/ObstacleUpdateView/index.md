# ObstacleUpdateView

View CRUD berbasis UpdateView untuk memperbarui Obstacle dan kembali ke tab issues proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class ObstacleUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas ObstacleForm untuk pembaruan data kendala. |
| [model](attributes/model.md) | Menentukan model Obstacle untuk view pembaruan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah simpan ke 'issues'. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Obstacle' ke context template. |

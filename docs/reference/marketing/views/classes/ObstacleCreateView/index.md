# ObstacleCreateView

View CRUD berbasis CreateView untuk menambahkan Obstacle baru dan kembali ke tab issues proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class ObstacleCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas ObstacleCreateForm untuk pembuatan data kendala. |
| [model](attributes/model.md) | Menentukan model Obstacle untuk view pembuatan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah simpan ke 'issues'. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Obstacle' ke context template. |

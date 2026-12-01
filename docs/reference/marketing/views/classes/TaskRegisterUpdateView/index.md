# TaskRegisterUpdateView

View CRUD berbasis UpdateView untuk memperbarui TaskRegister dan kembali ke tab schedule proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class TaskRegisterUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas TaskRegisterForm untuk pembaruan tugas jadwal. |
| [model](attributes/model.md) | Menentukan model TaskRegister untuk view pembaruan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah simpan ke 'schedule'. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Task Register' ke context template. |

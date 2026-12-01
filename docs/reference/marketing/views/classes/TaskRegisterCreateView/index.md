# TaskRegisterCreateView

View CRUD berbasis CreateView untuk membuat TaskRegister baru dan kembali ke tab schedule proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class TaskRegisterCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas TaskRegisterCreateForm untuk pembuatan tugas jadwal. |
| [model](attributes/model.md) | Menentukan model TaskRegister untuk view pembuatan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah simpan ke 'schedule'. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Task Register' ke context template. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal field project dan flow_step dari parameter query string ?project_id= dan ?step= bila valid. |

# BodRequestUpdateView

View CRUD berbasis UpdateView untuk mengubah BodRequest dan kembali ke tab approvals proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class BodRequestUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas BodRequestForm untuk pembaruan permintaan BoD. |
| [model](attributes/model.md) | Menentukan model BodRequest untuk view pembaruan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah simpan ke 'approvals'. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah BoD Request' ke context template. |

# BodRequestCreateView

View CRUD berbasis CreateView untuk membuat BodRequest baru dan kembali ke tab approvals proyek.

## Definition

- **Type:** Class
- **Namespace:** `marketing.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class BodRequestCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Menentukan form kelas BodRequestCreateForm untuk pembuatan permintaan BoD. |
| [model](attributes/model.md) | Menentukan model BodRequest untuk view pembuatan. |
| [tab_tujuan](attributes/tab_tujuan.md) | Menetapkan tab tujuan redirect sesudah simpan ke 'approvals'. |
| [template_name](attributes/template_name.md) | Menentukan template form 'marketing/generic_form.html'. |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi status awal objek dengan BodRequest.STARTING_STATUS sebelum menyimpan form. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah BoD Request' ke context template. |

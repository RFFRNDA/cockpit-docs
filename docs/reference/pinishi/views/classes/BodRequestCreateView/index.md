# BodRequestCreateView

View berbasis kelas untuk membuat permintaan BoD baru (`BodRequest`).

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class BodRequestCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan permintaan BoD (`BodRequestCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `BodRequest`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('approvals'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi `status` permintaan BoD baru dengan `BodRequest.NOT_SUBMITTED` sebelum menyimpan form. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah BoD Request' ke konteks template. |

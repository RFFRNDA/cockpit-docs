# BodRequestCreateView

View berbasis kelas untuk membuat permintaan BoD baru (`BodRequest`) di Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class BodRequestCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan permintaan BoD (`BodRequestCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `BodRequest`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi `status` permintaan baru dengan `BodRequest.STARTING_STATUS` sebelum menyimpan form. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah BoD Request' ke konteks template. |
| [get_form](methods/get_form.md) | Menyembunyikan input field `project` dengan `HiddenInput` apabila parameter `?project_id=` tersedia. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal field `project` dari query parameter `?project_id=` bila dikirim. |

# BodRequestUpdateView

View berbasis kelas untuk mengubah `BodRequest`.

## Definition

- **Type:** Class
- **Namespace:** `localization.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class BodRequestUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan permintaan BoD (`BodRequestForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `BodRequest`. |
| [template_name](attributes/template_name.md) | Template form generik ('localization/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah BoD Request' ke konteks template. |

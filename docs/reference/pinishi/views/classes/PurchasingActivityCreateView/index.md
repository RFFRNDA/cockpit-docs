# PurchasingActivityCreateView

View berbasis kelas untuk membuat langkah aktivitas pengadaan (`PurchasingActivity`) baru.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class PurchasingActivityCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembuatan aktivitas pengadaan (`PurchasingActivityCreateForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `PurchasingActivity`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('materials'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [form_valid](methods/form_valid.md) | Mengisi `status` aktivitas baru dengan 'In Progress' sebelum menyimpan form. |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Purchasing Activity' ke konteks template. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal `purchasing_plan` dan `shipment` dari parameter query string tautan. |

# PurchasingActivityUpdateView

View berbasis kelas untuk mengubah data `PurchasingActivity`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `UpdateView`

```python
class PurchasingActivityUpdateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form pembaruan aktivitas pengadaan (`PurchasingActivityForm`). |
| [model](attributes/model.md) | Model target yang diubah, yaitu `PurchasingActivity`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('materials'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Ubah Purchasing Activity' ke konteks template. |

# PaymentTermCreateView

View berbasis kelas untuk menambahkan instrumen pembayaran (`PaymentTerm`) ke suatu `PurchasingActivity`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`, `CreateView`

```python
class PaymentTermCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form termin pembayaran (`PaymentTermForm`). |
| [model](attributes/model.md) | Model target yang dibuat, yaitu `PaymentTerm`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('materials'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan judul halaman 'Tambah Instrumen Pembayaran' ke konteks template. |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal `purchasing_activity` dari query parameter `?purchasing_activity_id=`. |

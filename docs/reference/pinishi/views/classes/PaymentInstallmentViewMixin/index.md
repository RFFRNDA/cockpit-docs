# PaymentInstallmentViewMixin

Mixin dasar untuk form tambah dan ubah `PaymentInstallment` beserta script input nominal.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PulangKeProjectTerkait`

```python
class PaymentInstallmentViewMixin
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form cicilan pembayaran (`PaymentInstallmentForm`). |
| [model](attributes/model.md) | Model target yang dikelola mixin ini, yaitu `PaymentInstallment`. |
| [tab_tujuan](attributes/tab_tujuan.md) | Tab dashboard tujuan setelah penyimpanan ('materials'). |
| [template_name](attributes/template_name.md) | Template form generik ('pinishi/generic_form.html'). |
| [title](attributes/title.md) | Judul default halaman form yang diisi oleh subclass. |

## Methods

| Method | Description |
| :--- | :--- |
| [get_context_data](methods/get_context_data.md) | Menambahkan `title` serta script `js/shared/nominal-input.js` ke konteks template. |

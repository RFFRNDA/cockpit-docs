# PaymentInstallmentCreateView

View berbasis kelas untuk mencatat cicilan pembayaran baru (`PaymentInstallment`) pada suatu `PaymentTerm`.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.views`
- **Bases:** `PaymentInstallmentViewMixin`, `CreateView`

```python
class PaymentInstallmentCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [title](attributes/title.md) | Judul halaman form tambah cicilan ('Tambah Cicilan Pembayaran'). |

## Methods

| Method | Description |
| :--- | :--- |
| [get_initial](methods/get_initial.md) | Mengisi nilai awal `payment_term` dari query parameter `?payment_term_id=` bila berupa angka. |

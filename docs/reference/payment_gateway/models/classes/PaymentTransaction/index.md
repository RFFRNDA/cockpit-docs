# PaymentTransaction

Model yang mencatat transaksi pembayaran Payment Gateway beserta metode, referensi unik, dan statusnya.

## Definition

- **Type:** Class
- **Namespace:** `payment_gateway.models`
- **Bases:** `models.Model`

```python
class PaymentTransaction
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Nominal nilai transaksi pembayaran. |
| [created_at](attributes/created_at.md) | Waktu pencatatan transaksi pembayaran secara otomatis. |
| [investor_name](attributes/investor_name.md) | Nama investor yang terlibat dalam transaksi apabila ada. |
| [METHOD_CHOICES](attributes/METHOD_CHOICES.md) | Daftar pilihan metode pembayaran meliputi Virtual Account, QRIS, kartu kredit, SWIFT, BI-FAST, dan e-wallet. |
| [payment_method](attributes/payment_method.md) | Metode pembayaran yang digunakan sesuai pilihan pada METHOD_CHOICES. |
| [reference_id](attributes/reference_id.md) | Kode referensi unik transaksi pada Payment Gateway. |
| [STATUS_CHOICES](attributes/STATUS_CHOICES.md) | Daftar pilihan status transaksi pembayaran yaitu PENDING, SUCCESS, dan FAILED. |
| [transaction_status](attributes/transaction_status.md) | Status transaksi pembayaran sesuai pilihan pada STATUS_CHOICES. |
| [vendor_name](attributes/vendor_name.md) | Nama vendor yang terlibat dalam transaksi apabila ada. |

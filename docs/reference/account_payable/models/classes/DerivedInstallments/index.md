# DerivedInstallments

What `APEntry.derive_installments` did: installments made, payments tied to one that already existed, payments left without, installments that took their payment's new amount.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class DerivedInstallments
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created](attributes/created.md) | Jumlah `Installment` baru yang dibuat otomatis dari pembayaran ERP aktif. |
| [linked](attributes/linked.md) | Jumlah `ErpPayment` yang berhasil ditautkan ke `Installment` bebas bernominal sama. |
| [resized](attributes/resized.md) | Jumlah `Installment` cerminan pembayaran ERP yang ukurannya diubah mengikuti nominal baru pembayarannya. |
| [skipped](attributes/skipped.md) | Jumlah `ErpPayment` yang dilewati karena tidak ada ruang atau sudah dibuatkan cerminan sebelumnya. |

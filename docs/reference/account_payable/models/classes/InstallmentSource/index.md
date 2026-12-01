# InstallmentSource

The ERP payment (`account_payment`) an `Installment` was made from by `APEntry.derive_installments`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `ERPSourceBase`

```python
class InstallmentSource
```

## Remarks

OneToOne, like the other markers: an installment is made for at most one payment, and one payment
has at most one installment made for it. What it guards is that the installment came from ERP at
all: one without a marker is a plan treasury wrote here, and the sync never changes or removes it.
One with it follows its payment's amount and goes when the payment dies before a batch took it
(`etl.ap_entry_load.APEntryLoader`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [installment](attributes/installment.md) | Relasi one-to-one ke `Installment` yang dibuat sebagai cerminan pembayaran ERP. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `InstallmentSource` yang menjaga keunikan pasangan `source_table` dan `source_id`. |

# PaymentBatchLine

One installment proposed in one batch. The AP is `installment.ap_entry`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentBatchLine
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [added_by](attributes/added_by.md) | Relasi opsional ke pengguna yang menambahkan baris installment ke draft proposal. |
| [batch](attributes/batch.md) | Relasi foreign key ke `PaymentBatch` tempat baris ini diajukan. |
| [installment](attributes/installment.md) | Relasi foreign key ke `Installment` yang tercakup dalam baris proposal. |
| [objects](attributes/objects.md) | Manager bawaan `PaymentBatchLine` yang menggunakan `PaymentBatchLineQuerySet`. |
| [remark](attributes/remark.md) | Catatan keterangan pengusul pada satu baris proposal yang diisi saat draft. |
| [REMARK_LENGTH](attributes/REMARK_LENGTH.md) | Batas maksimum jumlah karakter (`500`) untuk catatan `remark` baris proposal. |

## Methods

| Method | Description |
| :--- | :--- |
| [figures_changed](methods/figures_changed.md) | The amount or due date of these installments changed under the lines that carry them. |
| [forget_review](methods/forget_review.md) | Delete the decisions on the lines of these installments in proposals not yet submitted. |
| [take_out_unsubmitted](methods/take_out_unsubmitted.md) | Take the lines of `installments` out of the proposals not submitted yet, a draft or one under review, and tell the reviewers whose answers went with them, by `notice`; returns the number of lines. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `PaymentBatchLine` yang memaksa keunikan pasangan `batch` dan `installment`. |

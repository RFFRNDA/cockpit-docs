# PaymentBatchBalance

One balance a payment proposal rests on: a `finance.OpeningBalance` row (one source in one currency) and the rate it was priced at.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentBatchBalance
```

## Remarks

A proposal rests on the rows that stood for its day when it was submitted, one per position. Deleting one of them
takes its pin off first (`PaymentBatch.drop_opening_balance`); `PROTECT` stops any other delete. `rate` is the IDR
one unit was worth then (1 for IDR; None when the currency had no rate), so the IDR figure the approvers saw does
not move with the rate table (`idr`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [balance](attributes/balance.md) | Relasi foreign key ke `finance.OpeningBalance` yang disematkan ke proposal. |
| [batch](attributes/batch.md) | Relasi foreign key ke `PaymentBatch` yang bersandar pada saldo ini. |
| [idr](attributes/idr.md) | The balance in IDR at the pinned rate; None when the currency had no rate. |
| [objects](attributes/objects.md) | Manager kustom `PaymentBatchBalanceManager`. |
| [OWNER](attributes/OWNER.md) | Konstanta penanda tipe pemilik (`'batch'`) yang dipakai layar saldo kas untuk merujuk proposal pembayaran. |
| [rate](attributes/rate.md) | Nilai kurs IDR per unit mata uang saldo saat dipin (`1` untuk IDR, atau null jika kurs tidak ditemukan). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `PaymentBatchBalance` dengan constraint keunikan pasangan `batch` dan `balance`. |

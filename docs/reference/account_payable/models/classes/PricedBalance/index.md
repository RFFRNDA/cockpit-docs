# PricedBalance

One balance a proposal reads, as its card and its submit dialog draw it (`PaymentBatch.opening_balance_priced`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class PricedBalance
```

## Remarks

`rate` and `rate_day` are None for rupiah and for a currency without a rate; a pinned row has no `rate_day`.`carried` is whether the row was written on another day than the one the proposal rests on, and `shared` the other
proposals that rest on the same row.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [carried](attributes/carried.md) | Penanda boolean apakah saldo berasal dari tanggal penulisan yang berbeda dari hari acuan proposal. |
| [idr](attributes/idr.md) | Nominal saldo dalam IDR setelah dikalikan kurs pada pin atau hari acuan, atau None jika kurs tidak tersedia. |
| [rate](attributes/rate.md) | Nilai kurs IDR per unit mata uang asing yang digunakan, atau None untuk IDR maupun mata uang tanpa kurs. |
| [rate_day](attributes/rate_day.md) | Tanggal kurs yang dipakai pada saldo draft, atau None untuk IDR, mata uang tanpa kurs, atau saldo yang sudah dipin. |
| [row](attributes/row.md) | Instance `finance.OpeningBalance` sumber saldo kas yang dinilai. |
| [shared](attributes/shared.md) | Daftar label proposal lain yang juga memakai baris `OpeningBalance` yang sama. |

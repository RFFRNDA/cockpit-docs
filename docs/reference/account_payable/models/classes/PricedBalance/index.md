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
| [carried](attributes/carried.md) | - |
| [idr](attributes/idr.md) | - |
| [rate](attributes/rate.md) | - |
| [rate_day](attributes/rate_day.md) | - |
| [row](attributes/row.md) | - |
| [shared](attributes/shared.md) | - |

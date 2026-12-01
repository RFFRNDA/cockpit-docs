# ErpStateTotal

The ERP payments of an AP in one `state`: how many and how much. `badge` is the `(label, tone)` of `ErpPayment.badge`, so the badge partial draws a total as it draws a payment.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class ErpStateTotal
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | Total nominal gabungan seluruh `ErpPayment` milik AP pada status `state`. |
| [badge](attributes/badge.md) | Tuple `(label, tone)` untuk rendering badge status dari `ErpPayment.badge_for`. |
| [count](attributes/count.md) | Jumlah dokumen `ErpPayment` pada status `state`. |
| [state](attributes/state.md) | Nilai string status pembayaran ERP yang diringkas. |

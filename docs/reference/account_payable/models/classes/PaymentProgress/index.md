# PaymentProgress

Whole percents of an AP's amount that add up to 100: paid, in a batch, and `remaining`, which is neither.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class PaymentProgress
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [in_batch](attributes/in_batch.md) | Persentase bulat nilai AP yang berada di proposal pembayaran terbuka atau disetujui namun belum dibayar. |
| [paid](attributes/paid.md) | Persentase bulat nilai AP yang sudah dibayar. |
| [remaining](attributes/remaining.md) | Persentase bulat sisa nilai AP yang belum dibayar maupun berada di dalam proposal. |

# TiePair

One suggested tie (`APEntry.suggest_ties`): `difference` is what the payment paid above (+) or below (-) the installment and `covers`.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class TiePair
```

## Remarks

`covers` are the other installments a posted payment larger than its installment also pays (`ErpPayment.also_pays`).`displaces` are payments not posted yet that hold `installment` by an automatic tie that fits badly; the posted
payment takes it and they go back to waiting for a match.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [covers](attributes/covers.md) | Tuple `Installment` tambahan yang ikut dilunasi oleh kelebihan pembayaran berstatus posted. |
| [difference](attributes/difference.md) | Selisih antara nominal pembayaran dengan jumlah nominal `installment` dan `covers`. |
| [displaces](attributes/displaces.md) | Tuple `ErpPayment` belum posted yang tautan otomatisnya ke `installment` akan digantikan oleh pembayaran posted ini. |
| [installment](attributes/installment.md) | Instance `Installment` tujuan pada pasangan tautan yang disarankan. |
| [payment](attributes/payment.md) | Instance `ErpPayment` yang disarankan untuk ditautkan ke `installment`. |

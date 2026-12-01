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
| [covers](attributes/covers.md) | - |
| [difference](attributes/difference.md) | - |
| [displaces](attributes/displaces.md) | - |
| [installment](attributes/installment.md) | - |
| [payment](attributes/payment.md) | - |

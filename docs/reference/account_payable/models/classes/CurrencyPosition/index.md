# CurrencyPosition

One currency of a proposal column: what it approves in that currency and what is left of that currency's cash.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class CurrencyPosition
```

## Remarks

`balance` is None when the proposal rests on no balance at all (`PaymentBatch.currency_positions_for`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [approved](attributes/approved.md) | - |
| [balance](attributes/balance.md) | - |
| [prefix](attributes/prefix.md) | How a screen writes the currency before an amount: `Rp` for rupiah, else the symbol. |
| [symbol](attributes/symbol.md) | - |

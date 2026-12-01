# WalletEntry

One movement of an investor's wallet; the balance is the sum of the rows.

## Definition

- **Type:** Class
- **Namespace:** `investment_portfolio.models`
- **Bases:** `models.Model`

```python
class WalletEntry
```

## Remarks

Amounts are signed (credit positive) and in the investor's`wallet_currency`. The wallet used to be one stored number that views
moved with float arithmetic, with no history behind it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ADJUSTMENT](attributes/ADJUSTMENT.md) | - |
| [amount](attributes/amount.md) | - |
| [created_at](attributes/created_at.md) | - |
| [DEPOSIT](attributes/DEPOSIT.md) | - |
| [INVESTMENT](attributes/INVESTMENT.md) | - |
| [investment](attributes/investment_2.md) | - |
| [investor](attributes/investor.md) | - |
| [kind](attributes/kind.md) | - |
| [KIND_CHOICES](attributes/KIND_CHOICES.md) | - |
| [OPENING](attributes/OPENING.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [debit_for](methods/debit_for.md) | Take `investment` out of its investor's wallet, converted on the investment date. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

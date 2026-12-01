# debit_for

Take `investment` out of its investor's wallet, converted on the investment date.

## Definition

- **Type:** Method
- **Namespace:** `investment_portfolio.models`
- **Class:** `WalletEntry`

```python
def debit_for(investment)
```

## Remarks

Raises ValidationError (`no_rate`, `not_positive`, `insufficient_balance`)
and writes nothing. The investor row is locked first, so two investments
cannot both pass the balance check on the same money.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `investment` | - | - |

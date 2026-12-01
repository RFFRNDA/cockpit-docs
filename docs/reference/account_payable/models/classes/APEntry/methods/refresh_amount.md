# refresh_amount

Set `amount` to the sum of the live ERP payments.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def refresh_amount()
```

## Remarks

A split keeps the payable whole; a cancelled piece or a reversed
payment drops out, so a reversal plus its re-issue counts once. All
dead: 0. An AP without ERP payments keeps its own amount, and so does
an imported document: its debits in ERP pay it, they do not size it.

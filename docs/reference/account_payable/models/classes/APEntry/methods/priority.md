# priority

Sort key, highest first: `weight`, then IDR amount, then age. No rate sorts last.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def priority(rates=None, today=None)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rates` | - | `None` |
| `today` | - | `None` |

# balance

Debit less credit, what ERP's `account_move_line.balance` is, for one row read without `with_balance`.

## Definition

- **Type:** Method
- **Namespace:** `gl_analytics.models`
- **Class:** `GLEntry`

```python
def balance()
```

## Remarks

A cached property, not a property: a row of `with_balance` holds the annotation under this name instead.

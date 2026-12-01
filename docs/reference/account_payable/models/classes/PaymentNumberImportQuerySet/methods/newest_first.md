# newest_first

The imports as the history reads them: the newest first, the later pk first among equals.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentNumberImportQuerySet`

```python
def newest_first()
```

## Remarks

Asked for after `with_counts`: a query that counts drops `Meta.ordering`, and the history then came out oldest first.

# last_pulled

When the invoices last came from ERP, by the Sync button or by the scheduled run, in local time.

## Definition

- **Type:** Function
- **Namespace:** `account_receivable.views`

```python
def last_pulled()
```

## Remarks

A run that failed sets its finish time too, so only one that ended done counts as a pull.

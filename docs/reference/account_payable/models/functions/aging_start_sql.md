# aging_start_sql

The SQL twin of `APEntry.aging_start`: an expression for the day an AP's age counts from.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.models`

```python
def aging_start_sql()
```

## Remarks

A query that ages or tests the age of an AP aliases this (`.alias(aging_day=aging_start_sql())`).

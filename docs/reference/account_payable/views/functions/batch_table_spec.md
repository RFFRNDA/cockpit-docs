# batch_table_spec

The proposal list as a table; the people offered under "Created by" are those who made one of `batches`.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def batch_table_spec(batches)
```

## Remarks

The rows are objects, not a queryset: `status` is derived from timestamps and, for an unsubmitted proposal, from
its events (`PaymentBatch.status`), and a copy of that rule in SQL could drift from it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `batches` | - | - |

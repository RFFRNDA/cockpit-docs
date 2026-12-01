# deciders_progress

The `DecidersProgress` of the columns that decide before the final one.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def deciders_progress(columns=None)
```

## Remarks

The final column has its starting answers and its holders are told it is their turn when they all have
answered every line (`deciders_done`). `columns` is `column_users()` for a caller that has read it already.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `columns` | - | `None` |

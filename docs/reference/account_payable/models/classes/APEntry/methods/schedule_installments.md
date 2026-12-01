# schedule_installments

Create one `Installment` per `(amount, due_date)` in `schedule`; due_date may be None.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def schedule_installments(schedule)
```

## Remarks

The cap "installments of one AP never exceed `amount`" spans
rows, so a CHECK constraint cannot hold it. The row lock on this AP
serializes two treasury sessions splitting the same payable.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `schedule` | - | - |

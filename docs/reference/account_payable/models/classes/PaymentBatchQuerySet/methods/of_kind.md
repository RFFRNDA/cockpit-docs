# of_kind

The proposals of the same kind as `by` works in: a trial run (a demo persona's) or a real one.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchQuerySet`

```python
def of_kind(by)
```

## Remarks

The two have different people for columns (`PaymentBatch.seated`), so a line a real person adds must not land
in a trial draft, nor the reverse.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |

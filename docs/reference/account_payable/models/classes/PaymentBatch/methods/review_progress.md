# review_progress

`(decided, total)`: the lines `by` has decided, of all the lines here. `by` defaults to the reviewer; with none, nothing is decided.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def review_progress(by=None)
```

## Remarks

Submitting asks for the reviewer's count; each other column has her own.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | `None` |

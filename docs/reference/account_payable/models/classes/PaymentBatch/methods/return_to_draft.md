# return_to_draft

Unlock a proposal under review, so Treasury may change its lines again. Any `SUBMIT` holder may, a stand-in included.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def return_to_draft(by)
```

## Remarks

The decisions of every review column stay: they are on the lines, and come back when a review starts again,
except for the lines whose figures changed meanwhile (`PaymentBatchLine.forget_review`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |

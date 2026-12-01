# take_out_unsubmitted

Take the lines of `installments` out of the proposals not submitted yet, a draft or one under review, and tell the reviewers whose answers went with them, by `notice`; returns the number of lines.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchLine`

```python
def take_out_unsubmitted(installments, notice)
```

## Remarks

The watchers of a draft are told that it changed (`PaymentBatch.remove_lines`); a submitted proposal keeps its
lines.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `installments` | - | - |
| `notice` | - | - |

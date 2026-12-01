# figures_changed

The amount or due date of these installments changed under the lines that carry them.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchLine`

```python
def figures_changed(installment_ids, by=None)
```

## Remarks

The one place that says what follows: the decisions on those lines in proposals not yet submitted are dropped
(`forget_review`), and the watchers of the drafts that hold them are told, `by` left out. Every writer of an
installment's figures calls it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `installment_ids` | - | - |
| `by` | - | `None` |

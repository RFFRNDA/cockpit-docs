# forget_review

Delete the decisions on the lines of these installments in proposals not yet submitted.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchLine`

```python
def forget_review(installment_ids)
```

## Remarks

What a reviewer decided is about the amount and due date the line had; when either changes under an
unsubmitted line the decision no longer stands and the reviewer decides it again. Submitted proposals are
never touched. Called by `figures_changed`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `installment_ids` | - | - |

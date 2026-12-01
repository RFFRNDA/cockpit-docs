# of_finalizers

The decision of a finalized batch: the approval cells of whoever finalized it.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `LineDecisionQuerySet`

```python
def of_finalizers()
```

## Remarks

One rule for every reader that asks what the finalizer decided, so none of them can read a review answer
(`LineDecision.REVIEW`) as that decision.

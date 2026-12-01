# answer

Write `by`'s answer on `line` in `stage`, with the remark she gave it; returns the `LineDecision`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `LineDecisionQuerySet`

```python
def answer(line, by, stage, approved, remark=None)
```

## Remarks

No remark (None) keeps the one she gave this same answer before, so pressing a tick again does not wipe what
she wrote under it; answering the other way, or giving an empty remark, leaves none. The caller holds the lock
of the proposal, which is what keeps the read and the write one step.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `line` | - | - |
| `by` | - | - |
| `stage` | - | - |
| `approved` | - | - |
| `remark` | - | `None` |

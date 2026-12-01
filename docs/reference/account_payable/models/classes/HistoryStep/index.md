# HistoryStep

One line of a proposal's history (`PaymentBatch.approval_history`): who did something, when, and what.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `NamedTuple`

```python
class HistoryStep
```

## Remarks

`kind` is `CREATED`, `FINALIZED`, a `PaymentBatchEvent` kind, or `ANSWERED`: one person's answers in one `stage`
of `LineDecision`, written before or after the submit (`after_submit`), with the `approved` and `rejected` counts
and `at` the last time she wrote one. Only the latest answer per line is stored, so an answer changed later shows once.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [after_submit](attributes/after_submit.md) | - |
| [ANSWERED](attributes/ANSWERED.md) | - |
| [approved](attributes/approved.md) | - |
| [at](attributes/at.md) | - |
| [by](attributes/by.md) | - |
| [CREATED](attributes/CREATED.md) | - |
| [FINALIZED](attributes/FINALIZED.md) | - |
| [kind](attributes/kind.md) | - |
| [rejected](attributes/rejected.md) | - |
| [stage](attributes/stage.md) | - |

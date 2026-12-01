# approval_history

What happened to the proposal, oldest first, as `HistoryStep`s: made, the review's start, return and submit, each person's answers per stage, and the finalize. Read from what is stored, nothing more: an answer a person changed, or one that was dropped, leaves no trace here (`LineDecision` keeps the latest). The answers of a person in one stage show in two steps when some were written before the submit and some after (`HistoryStep.after_submit`). A recorded proposal has no decisions, so its history is the one step of being made. The answers of a column`hidden_column_ids(viewer)` names are left out.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def approval_history(viewer)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `viewer` | - | - |

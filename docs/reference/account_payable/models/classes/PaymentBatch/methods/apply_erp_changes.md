# apply_erp_changes

Clean the draft of the lines ERP has moved past; `by` must be able to propose payments (Treasury).

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def apply_erp_changes(by, expected=None)
```

## Remarks

A line whose installment is paid leaves the draft and goes, with the other paid ones, into one recorded batch
(`record`, which judges them again once the lines are gone). A line whose payment ERP took back just leaves,
its installment free again. All or none: when `record` refuses, every line stays. Nothing stale is not an error.`expected` is the `stale_token` of the lines the person saw: another list under the lock (a sync landed since
the page was drawn) is refused and nothing is done, so a line nobody read is never recorded or removed.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `expected` | - | `None` |

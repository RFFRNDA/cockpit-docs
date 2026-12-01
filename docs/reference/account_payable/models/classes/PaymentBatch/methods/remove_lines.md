# remove_lines

Take lines out of the proposal under one lock, while it is at one of `stages`. The installments stay, free to reuse.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def remove_lines(lines, stages=('draft',), by=None)
```

## Remarks

Staff take lines out of a draft only: a proposal under review is locked for them. The delete of an AP
(`APEntry.delete_imported`) passes `ANY_STATUS`, and the sync (`PaymentBatchLine.take_out_unsubmitted`) a draft
or one under review; the answers given on the lines go with them. The watchers of a draft are told when it
was one (`by` is left out); a proposal at another stage is not a draft.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `lines` | - | - |
| `stages` | - | `('draft',)` |
| `by` | - | `None` |

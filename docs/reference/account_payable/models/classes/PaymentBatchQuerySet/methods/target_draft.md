# target_draft

The newest draft-phase proposal of `by`'s kind, or None: where a line goes when its person does not pick a draft.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchQuerySet`

```python
def target_draft(by)
```

## Remarks

A draft belongs to Treasury, not to whoever made it, so `by` does not narrow the answer to their own; only
to the kind they work in (`of_kind`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |

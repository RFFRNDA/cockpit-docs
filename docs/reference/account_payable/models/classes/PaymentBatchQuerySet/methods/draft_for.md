# draft_for

`(draft, made)`: the draft lines go into, made only when this is called, which is when there is a line to add.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchQuerySet`

```python
def draft_for(by, draft=None, new_note=None)
```

## Remarks

`draft` is the one picked, `new_note` (the title, '' for none) asks for a new one instead; with neither it is`target_draft`, or a new one when there is none. Shared by the list import and the add-to-batch dialog.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `draft` | - | `None` |
| `new_note` | - | `None` |

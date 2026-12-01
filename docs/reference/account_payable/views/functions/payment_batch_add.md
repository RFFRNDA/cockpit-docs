# payment_batch_add

The selected APs into a draft payment proposal; answers JSON for the dialog.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def payment_batch_add(request)
```

## Remarks

The draft is the one the dialog picked, else the newest one (`_read_picker`), and a new draft is made only once
there is something to put in it. When every open draft is under review and the post did not ask for a new one,
nothing is written and the answer carries the code `drafts_locked` and the reviewer's name, for the dialog to ask
before it posts again.
Each AP brings the installments and remainder its override names, or its
default. All in one transaction: one rejected AP leaves nothing behind. A
refusal lists the APs that can no longer be added, so the dialog drops them
and keeps the rest of the selection.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

# ap_batch_rows

One page of the APs selected for a batch, with what each would add: the body of the add-to-batch dialog.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_batch_rows(request)
```

## Remarks

A POST because the ids of a large selection do not fit a URL. Selected APs
that can no longer be added come back in `dropped` so the dialog forgets them.
The total of the ticks rides along; `only=total` answers with just the total,
for a tick that changes nothing else on screen. The open drafts the lines can go to ride along with the rows
(`_draft_choices`), since the dialog picks one next to them.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

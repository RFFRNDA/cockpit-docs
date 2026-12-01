# payment_batch_lines

Every line of one batch, for the dialog that confirms all of them, asked for when that dialog opens.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def payment_batch_lines(request, pk)
```

## Remarks

The page draws one page of the lines and the dialogs confirm the whole batch, so the page does not carry the
whole list for a dialog that may never open. Read by whoever reads the page. With a matrix, each line also
carries the reader's own decision, as the finalize dialog lists it, or as the reviewer's submit dialog does
while the proposal is under Treasury review.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

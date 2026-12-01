# open_review_columns

`[(user, lines left)]`: the review columns, the reviewer's own apart, that have lines without an answer.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def open_review_columns(reviewer=None)
```

## Remarks

The submit does not wait for them and their holders may still answer until the finalize: the dialog that submits
names them, and the notice sent at the submit tells them. `reviewer` defaults to the one who started the review.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `reviewer` | - | `None` |

# start_review

The head of Treasury (`SUBMIT`) takes the draft into review: it is locked for Treasury and `by` is its reviewer.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def start_review(by)
```

## Remarks

Lines can no longer be added, removed or edited until `return_to_draft`, and a matrix with the columns of
everyone who holds `REVIEW` appears (`review_columns`). Any number of drafts may be under review at once, by
one person or several. Starting a review does not give `by` a column: she has one only if she holds `REVIEW`,
and the submit waits for her answers only then. An empty draft is refused (`empty`), as is one holding a line
ERP has moved past (`stale_lines`). Whether the one who starts a review may also finalize is for Access
Control to say: her review answers and her approval are different rows (`LineDecision.stage`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |

# column_refusal

`(code, message)` of why `by` may not write her own column in the phase the proposal is in, else None.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def column_refusal(by)
```

## Remarks

Under Treasury review a column is each review column's (`review_only`); once submitted it is each matrix
member's (`decide_only`), and a column that is review answers (`review_stage_ids`) goes on being its holder's,
who needs `REVIEW` for it, not `DECIDE`. A cell written in the review stage (`_stage`) takes `REVIEW`, one written
in the approval stage takes `DECIDE`. It does not look at the phase itself: asked of a proposal that is neither
under review nor in the matrix, it answers as for the matrix. The one rule of who has buttons in her column:`_refuse_column_writer` raises it, the page draws its buttons by it, and `carried_answers` suggests by it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |

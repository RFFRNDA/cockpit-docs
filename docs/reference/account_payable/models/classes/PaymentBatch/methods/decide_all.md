# decide_all

`by` approves, or rejects, the lines with these ids (`among`) in their own column; returns the `AnswerPlan` done.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def decide_all(by, approved, remark='', *, among, expected)
```

## Remarks

`among` is the lines the page showed under its search and filter, all pages of them; the caller works it out
with the page's own rules. A line `by` answered the other way is rewritten, one answered the same way is left
as it is, and one ERP paid or cancelled is skipped when approving (`answer_plan`). The column is the one`review_line` writes under Treasury review and `decide` writes in the matrix, and `_refuse_column_writer` asks
who may. A non-empty `remark` is written on every line answered, the ones already answered this way included.
`expected` is the `token` of the plan the person read; when the lines or what they hold have changed since
(another tab, a sync), nothing is written (`changed`). A plan with nothing to write is refused (`nothing_to_write`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `approved` | - | - |
| `remark` | - | `''` |
| `among` | - | - |
| `expected` | - | - |

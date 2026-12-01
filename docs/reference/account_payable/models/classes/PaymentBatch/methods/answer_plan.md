# answer_plan

The `AnswerPlan` of `by` answering the lines with these ids (`among`, this proposal's) as `approved`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def answer_plan(by, approved, among, remark='', *, moved=None, held=None)
```

## Remarks

Reading only: the page shows it before the click (no remark typed yet), and `decide_all` computes it again
under the lock with the remark. A line ERP paid or cancelled (`stale_lines`) is skipped when approving, as`decide` refuses it, and answered when rejecting, as `decide` allows. A non-empty `remark` is written on every
line answered, one already answered this way with another remark included; an empty one leaves a held remark alone:
the box that sends it starts empty, where a line's own box holds the remark and clears it when emptied
(`LineDecisionQuerySet.answer`).
`moved` (the ids `stale_lines` gives) and `held` (`{line id: (approved, remark)}` of `by`'s own column) are
what a caller that already read them passes in, so the page asks for its two plans with no query. Without
them the plan reads both, as `decide_all` must under its lock.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `approved` | - | - |
| `among` | - | - |
| `remark` | - | `''` |
| `moved` | - | `None` |
| `held` | - | `None` |

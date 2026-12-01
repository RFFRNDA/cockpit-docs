# review_columns

The people with a column in the Treasury review, in matrix order: the holders of `REVIEW`, the reviewer among them if she holds it.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def review_columns(reviewer=None, holders=None, here=None)
```

## Remarks

Whoever holds `REVIEW` has one, whatever else she holds: who may review and who may finalize is decided in
Access Control, and the review answers are kept apart from the approval (`LineDecision.stage`). The reviewer
has hers whether or not a seat is hers, but only while she holds `REVIEW`. `reviewer` is the one who started the review, which is`self.reviewer` unless the review was just returned. `holders` is `holders(rbac.REVIEW, wildcard=False)` and`here` is `seating.read()`: a caller that lists many batches reads them once and passes them in. The order
is the seats' (`ApprovalSeat`), then the names of the roles and of the people.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `reviewer` | - | `None` |
| `holders` | - | `None` |
| `here` | - | `None` |

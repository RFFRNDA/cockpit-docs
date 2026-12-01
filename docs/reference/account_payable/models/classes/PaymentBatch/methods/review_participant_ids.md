# review_participant_ids

Ids of the people who had a column in the review, which the matrix still draws after the submit.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def review_participant_ids()
```

## Remarks

A proposal submitted before the review had several columns has no `ReviewParticipant` row, and its one
review column is the reviewer's, whom the event log names (`reviewed_by_id`).

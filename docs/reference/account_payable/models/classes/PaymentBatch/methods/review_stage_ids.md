# review_stage_ids

Ids of the people whose cells in the matrix are their review answers: the participants who do not also hold the final approval.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def review_stage_ids()
```

## Remarks

They answer in the review stage until the finalize (`_stage`), and the final column does not wait for them
(`_first_stage`). A participant who also finalizes (`ReviewParticipant.approves_too`) has her own approval cells in
the matrix; her review answers stay as a record.

Read once per instance after the submit: the rows are written at the submit and not changed afterwards, and the
page, the writers and the feed each ask it many times.

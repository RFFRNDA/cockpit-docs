# submit

The reviewer sends the proposal under review to the matrix.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def submit(by)
```

## Remarks

`by` must hold `SUBMIT` and be the one who started the review (`reviewer`); Treasury staff cannot submit.
If the reviewer has a column (she holds `REVIEW`), every line needs her decision (`undecided`); one who only
steers has none to complete. None may be one ERP moved past (`stale_lines`), and none
the review approved in every column may be one the CEO approved in another proposal (`already_approved`).
Any number of proposals may wait for approval at once. The other review columns are not waited for.

The column of whoever finalizes gets no cell here. Its starting answers appear once every column that decides
before it has answered every line (`deciders_done`), and are what those columns answered alike
(`starting_answers`): shown to her, written only when she answers a line or finalizes. After this a review
column goes on answering in the review stage until the finalize (`decide`), and who they were is kept
(`ReviewParticipant`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |

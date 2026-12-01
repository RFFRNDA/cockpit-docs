# stale_lines

The lines ERP has moved past, each carrying `erp_state`: 'paid' or 'taken_back'. None for a recorded batch.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def stale_lines()
```

## Remarks

A draft or a batch in review: every line whose installment is paid or taken back. A finalized batch: only the
lines the finalizer approved whose payment was taken back, since a paid line there is the money going out and a
rejected one asks nothing of ERP. A recorded batch is `lines_no_longer_paid`'s.

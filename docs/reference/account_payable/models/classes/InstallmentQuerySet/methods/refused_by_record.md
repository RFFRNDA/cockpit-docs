# refused_by_record

`{pk: code}` of the rows here that cannot go into a recorded batch: 'not_paid' or 'in_another_batch'.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def refused_by_record()
```

## Remarks

The rules of `PaymentBatch.record`. 'in_another_batch' is `locked` or `recorded`: the CEO's approvals and the
open proposals are not Treasury's to overwrite, and a payment run is recorded once.

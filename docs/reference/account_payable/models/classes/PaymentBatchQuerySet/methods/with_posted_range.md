# with_posted_range

Annotate `first_posted_on` and `last_posted_on`: the earliest and the latest day ERP's status log shows a payment of the batch turned posted (`ErpPayment.posted_on`); None for both when no payment has one.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchQuerySet`

```python
def with_posted_range()
```

## Remarks

One statement for a whole list of batches; `PaymentBatch.posted_range` reads them, and asks the database
itself when the batch did not come from here.

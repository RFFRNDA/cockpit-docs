# with_unpaid_lines

Annotate `unpaid_lines`: for a recorded batch, its lines whose installment is not paid any more.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatchQuerySet`

```python
def with_unpaid_lines()
```

## Remarks

Zero for any other batch, where "not paid" is the normal state (see `PaymentBatch.lines_no_longer_paid`).

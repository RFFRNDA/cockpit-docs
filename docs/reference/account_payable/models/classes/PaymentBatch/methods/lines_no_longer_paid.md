# lines_no_longer_paid

The lines of a recorded batch whose installment is not paid any more; none for any other batch.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def lines_no_longer_paid()
```

## Remarks

Every installment of a recorded batch had a posted payment when it was made, so a line that is unpaid now
means ERP took the payment back (cancelled, reversed, deleted or reset to draft) or its link was released.
An ERP re-issue posted under the same number pays the installment again and is not reported. In a batch
the CEO approved "not paid" is the normal state before the money goes out, so the same question cannot be
asked of it.

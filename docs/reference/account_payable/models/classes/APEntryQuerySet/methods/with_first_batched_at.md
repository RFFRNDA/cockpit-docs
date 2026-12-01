# with_first_batched_at

Annotate `first_batched_at`: when an installment of the AP was first submitted in a batch, or None.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_first_batched_at()
```

## Remarks

A recorded batch is not a submission: it was made after the money went out, so a payment ERP moved later
is not one that dodged the approval it never had.

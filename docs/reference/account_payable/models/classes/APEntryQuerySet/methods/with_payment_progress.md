# with_payment_progress

Annotate `paid_amount` and `batched_amount`, in the AP's currency, for `APEntry.payment_progress`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_payment_progress()
```

## Remarks

Paid is what went out by the rule of `_status`: the posted ERP payments, or for an AP
without ERP payments the installments treasury recorded paid. Batched is what sits in a
batch still open or approved by the finalizer and is not paid: the installments of`InstallmentQuerySet.locked`, less those a payment realizes.

DEBT: an installment recorded paid by hand on an AP that also has ERP payments counts as
neither paid nor batched, so it reads as remaining until ERP posts its debit. Recording one
is refused once an ERP payment exists, so only a debit that arrives afterwards makes it.
Counting a manual payment as paid unless an ERP payment realizes the installment removes it.

# with_standing

Annotate `standing`, for every row in one query: 'paid', 'approved', 'in_batch', 'linked' or 'free'.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def with_standing()
```

## Remarks

The first that holds wins: paid (not `unpaid`), approved by the finalizer, in a batch still open
(the rest of `locked`), linked to an ERP payment that is not paid yet, else free. "In a batch"
is `locked`, so an installment on a line the finalizer rejected is free again, as `free` says.

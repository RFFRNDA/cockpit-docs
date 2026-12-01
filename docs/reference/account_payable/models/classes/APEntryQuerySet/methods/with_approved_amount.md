# with_approved_amount

Annotate `approved_amount`: the part of `amount` approved for payment.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_approved_amount()
```

## Remarks

An approved installment ERP paid for less counts at what was paid: the rest was not carried (see`APEntry.apply_ties`), so the AP is not approved for it.

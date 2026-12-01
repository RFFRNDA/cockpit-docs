# approved

Installments whose approval by the finalizer (CEO) counts: approved on record and not on hold.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def approved()
```

## Remarks

An approval is on hold while ERP has taken the payment back and no live payment realizes the installment again
(`taken_back`). Derived on every read and never stored, so a payment tied again makes the approval count with no
action by anyone. Every reader of "approved" goes through here, `held_by` and `finalize`'s clash check included.

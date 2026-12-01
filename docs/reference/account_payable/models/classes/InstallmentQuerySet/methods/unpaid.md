# unpaid

Not paid: `Installment.is_paid` is false, whatever batch it sits in.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def unpaid()
```

## Remarks

Paid is recorded by treasury, or realized by an ERP payment in the paid
state. A draft ERP payment can be linked before the CEO has seen the
installment, so it does not count as paid.

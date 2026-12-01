# paid

Paid: `Installment.is_paid` is true. Whatever is not `unpaid`, so the two cannot disagree (a test holds them).

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def paid()
```

## Remarks

Written as what makes a row paid, not as the exclusion of `unpaid`, whose NOT INs would nest inside the
correlated EXISTS of `with_erp_state` and `taken_back`. A payment pays the installment it is tied to and the
ones it also pays (`ErpPayment.also_pays`).

# clean

The installment paid is one of this payment's own AP.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `ErpPayment`

```python
def clean()
```

## Remarks

`installment.ap_entry` and `entry` are two ways to the AP; a CHECK cannot read the other table, so the rule
lives here for the admin, and every writer in code (`link_installment`, `link_to_installment`, the sync)
only picks installments of `entry`.

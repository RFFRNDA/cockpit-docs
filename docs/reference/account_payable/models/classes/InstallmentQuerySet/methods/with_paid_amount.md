# with_paid_amount

Annotate `paid_amount`: what the posted ERP payments tied to the installment add up to; None with no such payment.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def with_paid_amount()
```

## Remarks

It differs from `amount` when treasury tied a payment of another amount by hand (`ErpPayment.link_to_installment`).
What such a payment also pays (`ErpPayment.also_pays`) is another installment's, so it is taken out here.

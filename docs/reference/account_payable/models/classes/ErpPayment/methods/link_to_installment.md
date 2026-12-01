# link_to_installment

Treasury ties this payment to `installment` of the same AP, whatever the two amounts are.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `ErpPayment`

```python
def link_to_installment(installment)
```

## Remarks

For what the automatic match leaves out (a bank fee, a rounding, a payment that shrank).
Refused for a dead payment, for a posted one that already pays another installment, for an
installment of another AP, and for one another live payment already realizes. Works on an AP
of any status: it is bookkeeping, not scheduling.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `installment` | - | - |

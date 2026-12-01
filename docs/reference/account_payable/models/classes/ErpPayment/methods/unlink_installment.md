# unlink_installment

Treasury lets go of the installment this payment pays; allowed for a dead payment too, which frees its installment.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `ErpPayment`

```python
def unlink_installment()
```

## Remarks

Refused for a posted payment: the money went out under that installment, and letting go would make it unpaid again.
The payment stays untied: the automatic match never ties it again, only treasury's own tie does.

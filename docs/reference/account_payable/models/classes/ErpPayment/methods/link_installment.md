# link_installment

Point `installment` at a free installment of this AP with exactly this amount, unless treasury decided by hand.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `ErpPayment`

```python
def link_installment(pool=None)
```

## Remarks

Free: no other live payment realizes it; a reversed one leaves its
installment to the re-issue. Of several, the one the CEO approved
comes first, then one in a batch still open, then the oldest. The
payment's state and the installment's standing do not matter: ERP is
the record, so a posted payment ties to an installment nobody approved
too. A tie the match made stays while the two amounts agree; once the
payment's amount changed it gives way to a free installment of the new
amount, or is cleared when there is none, except a tie to one made from
an ERP payment (`InstallmentSource`), which takes the payment's new
amount instead (`APEntry._follow_payments`), and the tie of a posted
payment, which the money went out under. A tie or a release treasury
made by hand (`installment_link`) is never touched. A legacy tie, made
before the app recorded who tied it, is never cleared and gives way only
when it holds one made from an ERP payment. The caller saves`installment` and `installment_link`.
`pool` is the `InstallmentPool` of a run that matches many payments; it is told what this one now holds,
so the payment after it sees that. Without one, the pool is read for this payment's AP alone.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `pool` | - | `None` |

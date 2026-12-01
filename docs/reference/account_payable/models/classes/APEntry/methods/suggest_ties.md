# suggest_ties

`TiePair`s of live ERP payments that pay nothing and free installments, for treasury to confirm; writes nothing.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def suggest_ties(only=None)
```

## Remarks

For what the exact-amount match leaves out (`link_payments`): ERP paid 40 of a plan of 30 and 70, or only
one payment of two exists yet. An equal amount comes first, as that match would tie it; then a posted payment
before one not posted, since its money is out; then the installment the CEO approved, then one in a batch
still open, then the rest (`_free_installments`), the nearest amount first in each. A posted payment with no
free installment left may take one a payment not posted holds badly (`_loose_installments`). One posted for
more than its installment also pays the free installments the rest covers (`TiePair.covers`). A payment
treasury let go of by hand is left out, a payment that pays an installment stays where it is, and one
installment is offered to one payment. Ordered by payment. `only` are the payment numbers to consider, when
a caller works on a list.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `only` | - | `None` |

# derive_installments

Give every live ERP payment without an installment one, within what is still unscheduled.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def derive_installments()
```

## Remarks

The termin of a payment split in ERP exist there before anyone planned them here.
First every payment is tied to a free installment of its amount; then each one left over
gets an installment of its own amount, no due date, only while `unscheduled_amount` still
holds it, so installments never pass `amount` (an original payment of the whole amount
beside a plan that splits it is skipped, not doubled). Payments left over are counted as
skipped and stay "not linked yet". A payment treasury let go of by hand is left as it is.
Safe to repeat. Refused like `schedule_installments` when the AP is not open.

What is made here carries an `InstallmentSource` naming its payment, which is how the sync
tells it from a plan treasury wrote: it follows the payment's amount (`_follow_payments`)
and goes when the payment dies before a batch took it. A payment that already has one made
for it is skipped, so a second one never claims the same payment.

The sync derives a chunk of payables with the same rules at once (`derive_locked`), and this is the chunk of one.

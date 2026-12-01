# payment_progress

`PaymentProgress` of this AP, or None while it has no amount. Needs `with_payment_progress`.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

Whole percents, rounded down, so a bar that is not full never reads 100 and the rest
absorbs the rounding. Paid and batched are held to the amount: an overpaid AP is full.

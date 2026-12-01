# opening_balance

IDR cash on hand the decision is made against, or None: no balance written for the day, or one without a rate.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

A partial sum would pass for the whole cash on hand, so one currency without a rate leaves the total unknown.

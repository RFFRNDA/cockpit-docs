# opening_balance_day

The day of the balances this proposal reads, the latest day any of its rows was written; None without rows.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

A choice rests on a day something was written for, and what a draft takes was written today, so this is that
day. Derived from the rows, not stored: a stored day could disagree with them.

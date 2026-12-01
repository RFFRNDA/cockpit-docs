# week_ordinal

1 for the first batch submitted in its week, 2 for the next, and so on; None for a draft and a recorded batch.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

Derived from `submitted_at` and the batch's place among the others of that week, so no column goes stale.
A recorded batch is not named by its week (`default_title`), so it neither has a number nor takes one from the others.
Deleting a submitted batch (`discard` by a holder of the Delete level of `PROPOSALS`, or by hand in the admin) moves the later ones
of its week up by one.

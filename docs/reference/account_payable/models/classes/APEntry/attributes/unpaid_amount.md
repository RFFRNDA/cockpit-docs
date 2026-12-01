# unpaid_amount

What of `amount` is not paid yet, in the AP's currency, or None while it has no amount.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

The `paid_amount` of `with_payment_progress`, so "paid" is what the payment bar counts; an
overpaid AP has nothing unpaid, as the bar reads it full. A batch does not reduce it: what
sits in one has not been paid, which is why the bar's rest (`PaymentProgress.remaining`,
what is neither paid nor in a batch) is smaller than this. A cancelled AP owes nothing, so it has 0.

What is not paid yet of one AP is written twice: in SQL by `with_payment_progress` as `remaining_amount` (the list's
columns and their sums), and here for a row loaded without it, which a row loaded with it answers from. `UnpaidRuleTests`
holds the two to each other, cancelled AP included. `unpaid_plan` reads the payments its own way, for the days an
open AP is still owed on; it ignores the cancelled ones because it starts from the open APs.

DEBT: `amount` is the sum of the live ERP payments, so a termin ERP has not made a payment for yet
is not in what is unpaid. The AP window shows `bill_remaining` instead where ERP gave a figure; a
figure for every AP, which `bill_remaining` lists the gaps of, removes this.
An AP loaded without `with_payment_progress` asks for `paid_amount` with one query more.

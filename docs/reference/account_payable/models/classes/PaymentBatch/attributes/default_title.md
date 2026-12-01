# default_title

The name a proposal has before anyone titles it: the week it was submitted in, and which of that week's it was from the second on.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

The week is the one that starts on a Monday, and its number counts the Mondays of the month that Monday falls in,
so the week of 26 October to 1 November is week 4 of October. It does not identify the proposal (`pk` does):
two proposals of one week differ only by the number after the week, and a draft has no week. A recorded batch is
named by the days its payments were set to posted instead (`_recorded_title`): the list was made after them.

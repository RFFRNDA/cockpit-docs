# btd_vers

The BTD/VER numbers in the Check No of this AP's payments, each once, sorted: what vendors quote about it.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

One query over the distinct Check No texts, so an AP of hundreds of payments costs no more than one of two.
A dead payment counts: its document is still the one people ask about. Nothing is stored; the AP is
grouped by its bill as before, so two documents under one bill both show.

DEBT: a payment stored before the Check No column existed reads blank until the AP sync runs once
without `--changed-only`, so its AP shows no line, the same as an AP that has no number. That run removes it.

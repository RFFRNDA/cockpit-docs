# opening_balance_priced

`opening_balance_lines` with the rate each foreign amount was priced at, and who else rests on the row, as`PricedBalance` lines.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

A pinned row shows the rate kept on the pin and no day, which is not kept (`PaymentBatchBalance.rate`). A
draft that takes its balances shows today's rate and the day it is of. Rupiah, and a currency without a rate,
have neither. `carried` is whether the row was written on another day than the one the proposal rests on
(`OpeningBalance.stands_in_on`), and `shared` the other proposals that rest on the same row (`_shared_with`):
both are said as facts, not judged.

# currency_positions_for

`[CurrencyPosition]` of `user`'s column, one per currency, rupiah first; empty when all of it is rupiah.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def currency_positions_for(user, lines=None, decisions=None)
```

## Remarks

Approved is in the currency of the lines, and the balance is what the proposal's cash of that currency (the
balances it rests on, `opening_balance_lines`) is left with once the approved lines paid out of cash are taken
from it (`_cash_ids`): a currency approved with no cash of its own is short by all of it, and so is negative.
Neither needs a rate. The balance is None only when the proposal rests on no balance at all. `lines` and`decisions` are as for `approved_total_idr_for`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |
| `lines` | - | `None` |
| `decisions` | - | `None` |

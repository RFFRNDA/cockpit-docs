# choose_opening_balance

Rest this proposal on the balances that stand on `day`, in place of what it rested on or would take unasked.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def choose_opening_balance(by, day)
```

## Remarks

Treasury's, from the draft until the proposal is finalized. `day` must be a day something was written for: a
day with nothing would quietly bring in an older one, and a mistyped date is the likeliest way to ask for it.
Choosing the day the proposal already rests on brings in the rows written for it since (`newer_opening_balances`).

The approvals already ticked stay: they are on lines, and only the balance left beside them moves. Every
position is priced again at the rates of the day the proposal is decided on (`balance_day`). One audit log row
says who did it and which rows the proposal rested on before and after.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `day` | - | - |

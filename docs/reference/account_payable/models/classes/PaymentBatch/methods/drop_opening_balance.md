# drop_opening_balance

Take `row` off what this proposal rests on, at any stage: whoever deletes that allocation decides, not this proposal.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def drop_opening_balance(by, row)
```

## Remarks

Only the pin of `row` goes. The others keep the rate they were priced at, which `_pin` would price again. A
proposal already submitted then reads one balance less, and none when `row` was its only one. One audit log row
says which rows it rested on before and after, as `unlink_opening_balance` does. Returns whether it rested on`row`. It asks nothing of `by`: `cash_balance_delete` has asked `CASH_BALANCE` at Delete.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |
| `row` | - | - |

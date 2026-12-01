# unlink_opening_balance

Take every pinned balance off this proposal, the way back from `choose_opening_balance`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def unlink_opening_balance(by)
```

## Remarks

Same people and same stages as the choice. A draft then takes what it would take unasked (`_auto_rows`); a
proposal already submitted rests on none, and says so. The approvals already ticked stay: they are on lines.
One audit log row says which rows it rested on before and which it reads now. Returns whether anything was
pinned: with none (another tab got there first) nothing happens.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `by` | - | - |

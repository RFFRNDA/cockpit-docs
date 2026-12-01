# newer_opening_balances

The rows written after the ones this proposal rests on that change what stands on its day, until it is finalized.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def newer_opening_balances()
```

## Remarks

Only a proposal with rows pinned (a choice, or one submitted) has any: a draft that takes its balances reads
the newest as it is. For a position it rests on, a newer row is news when it changes the figure or ends the
position before the day, and not when it repeats the figure or only gives it an `expiry_date` after the day:
the figure the approvers saw has not moved. A position it does not rest on is news while it stands on the day.

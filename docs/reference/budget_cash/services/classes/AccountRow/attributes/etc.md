# etc

Cost to end: what the line is still expected to cost, on top of what was billed.

## Definition

- **Type:** Attribute
- **Namespace:** `budget_cash.services`
- **Class:** `AccountRow`
- **Annotation:** `Decimal \| None`

```python
etc: Decimal | None
```

## Remarks

A line with a material forecast uses it (never below what is already ordered); any other line has
no forecast, so its cost to end is what `eac` leaves above the actual: the budget still unspent,
or the commitment still unbilled if that is larger. None for a bucket without a budget.

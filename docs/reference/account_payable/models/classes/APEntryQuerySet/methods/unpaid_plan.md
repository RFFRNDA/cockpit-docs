# unpaid_plan

`(now, planned, skipped)`: `unpaid_by_day` row by row, before it is summed per day.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def unpaid_plan(today, rates)
```

## Remarks

`now` is `{AP pk: IDR}` owed now, which lands on tomorrow; `planned` is`{installment pk: (due date, IDR)}` for each unpaid installment due after`today`, capped at what its AP still owes. The AP Agent lists these rows
behind its cash-out figures, so a figure and its rows add up alike.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |
| `rates` | - | - |

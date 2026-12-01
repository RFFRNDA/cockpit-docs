# etc_by_month

`etc` spread evenly over the months its WBS node is scheduled, from this month on; None holds the unscheduled.

## Definition

- **Type:** Method
- **Namespace:** `budget_cash.services`
- **Class:** `AccountRow`

```python
def etc_by_month(today: date) -> dict[date | None, Decimal]
```

## Remarks

A node already past its end puts the rest in this month. The ERP plans no rupiah per month, so this is
an estimate of this page, like `MaterialPicture.planned_by_month`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | `date` | - |

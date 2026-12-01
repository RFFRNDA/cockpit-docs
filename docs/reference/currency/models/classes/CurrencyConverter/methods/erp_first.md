# erp_first

``queryset`` ordered by date, and within a day the rate ERP gave first, then the oldest row.

## Definition

- **Type:** Method
- **Namespace:** `currency.models`
- **Class:** `CurrencyConverter`

```python
def erp_first(queryset, *, latest_first=False)
```

## Remarks

``latest_first`` orders the dates descending (the day on or before one asked). Every reader of
the rates orders this way, in Python (`currency.rates.load_rates`) and in SQL
(`currency.sql.idr_amount`) alike, so the rate of a day is the same wherever it is read.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `queryset` | - | - |
| `latest_first` | - | `False` |

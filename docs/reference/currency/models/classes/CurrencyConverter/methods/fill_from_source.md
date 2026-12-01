# fill_from_source

Record the rate each source row gave, one rate row per distinct (currency, day, value).

## Definition

- **Type:** Method
- **Namespace:** `currency.models`
- **Class:** `CurrencyConverter`

```python
def fill_from_source(source_table, observations, dry_run=False)
```

## Remarks

``observations`` is ``[(currency_id, day, rate, source_id), ...]``: the rate that source row
(an ERP payment) carries and the day it applies to. A rate already stored for that currency,
day and value is shared, not duplicated, and a source row whose rate changed is moved to the
rate it gives now. Nothing a person typed is touched: rows without a source stay as they are,
and a rate row is never deleted here, so one left with no source falls back to being an
ordinary rate.

Returns ``(rate rows added, days whose source rows disagree)``; a dry run counts without writing.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `source_table` | - | - |
| `observations` | - | - |
| `dry_run` | - | `False` |

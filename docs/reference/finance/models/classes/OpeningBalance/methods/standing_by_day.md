# standing_by_day

`{day: balances standing on it}` for each day from `first` to `last`; a day nothing stands on maps to [].

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `OpeningBalance`

```python
def standing_by_day(first, last)
```

## Remarks

What stands on a day is the newest row of each position dated on or before it, so the `date` of a row ends the
one before it. A newest row past its `expiry_date` leaves the position empty: the older row is not read again,
since the newer one is what Treasury wrote last. One read serves every day: the newest row of each position
dated on or before `first`, and every row after it up to `last`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `first` | - | - |
| `last` | - | - |

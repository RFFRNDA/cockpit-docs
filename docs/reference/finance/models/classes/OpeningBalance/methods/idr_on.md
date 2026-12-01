# idr_on

This amount in IDR at the rate of `day`; None when its currency has no rate at all.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `OpeningBalance`

```python
def idr_on(day, rates=None)
```

## Remarks

`rates` is a `currency.rates.RateBook` the caller already loaded; a foreign row loads one when it is not given.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `day` | - | - |
| `rates` | - | `None` |

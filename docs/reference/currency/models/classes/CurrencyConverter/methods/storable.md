# storable

``rate`` rounded to what `value_to_idr` holds; None when it cannot hold it.

## Definition

- **Type:** Method
- **Namespace:** `currency.models`
- **Class:** `CurrencyConverter`

```python
def storable(rate)
```

## Remarks

A zero rate turns every amount into zero, and one past the column's
range is refused by the database: both are better as "no rate".

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rate` | - | - |

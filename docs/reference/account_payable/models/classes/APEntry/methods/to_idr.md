# to_idr

`amount` of this AP's currency in IDR at the rate in force on `day`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def to_idr(amount, day, rates=None)
```

## Remarks

None when the currency has no rate at all: the caller shows that no
rate exists instead of a foreign amount labelled as rupiah. `rates`
(a `currency.rates.RateBook`) saves the queries per call when
converting many amounts.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `amount` | - | - |
| `day` | - | - |
| `rates` | - | `None` |

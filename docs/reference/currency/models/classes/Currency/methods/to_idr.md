# to_idr

`amount` of this currency in IDR at the rate in force on `day`.

## Definition

- **Type:** Method
- **Namespace:** `currency.models`
- **Class:** `Currency`

```python
def to_idr(amount, day)
```

## Remarks

None when a foreign currency has no rate at all. Callers decide what
to show; passing the foreign amount through as rupiah would look like
a real figure.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `amount` | - | - |
| `day` | - | - |

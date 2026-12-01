# weight

Payment priority from 1 to 25: age score times IDR size score, each 1 to 5.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def weight(rates=None, today=None)
```

## Remarks

Computed on read like `amount_idr`, since the age grows every day.
None when the amount has no rate to IDR.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rates` | - | `None` |
| `today` | - | `None` |

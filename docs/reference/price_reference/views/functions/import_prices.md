# import_prices

Upload a sheet of quoted prices.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def import_prices(request)
```

## Remarks

The whole file is checked before the first row is stored. A partly applied
upload is the shape of problem nobody can unpick afterwards, so by default
one unreadable row stops all of it and says which row it was.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

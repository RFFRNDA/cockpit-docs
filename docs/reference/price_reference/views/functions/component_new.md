# component_new

Record an item nobody has bought, so it can be found at all.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def component_new(request)
```

## Remarks

The one gap the purchase history cannot close by itself: an item never
ordered has no purchase order line, so no amount of syncing makes it
searchable. Somebody has to say it exists.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

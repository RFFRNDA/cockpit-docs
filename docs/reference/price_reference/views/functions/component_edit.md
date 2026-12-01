# component_edit

Correct an item that exists only here.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def component_edit(request, pk: int)
```

## Remarks

Items that came from the purchase history are not editable, and that is
arithmetic rather than policy: the next sync rewrites them from the source.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | `int` | - |

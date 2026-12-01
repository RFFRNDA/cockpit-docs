# observation_new

Add one quoted price to a component, whatever the component's origin.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def observation_new(request, pk: int)
```

## Remarks

Attaching to an item that came from the ERP is the ordinary case, not an
exception: the useful thing to record is usually "here is a fresh quotation
for something we have bought before".

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | `int` | - |

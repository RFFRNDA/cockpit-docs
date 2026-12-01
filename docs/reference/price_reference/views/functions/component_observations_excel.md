# component_observations_excel

Every price recorded against one component, whatever its origin.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def component_observations_excel(request, pk: int)
```

## Remarks

Both tables on the detail page in one sheet, because the question the file
answers is "what do we know about this item" and splitting the answer across
two files invites one of them to travel alone.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | `int` | - |

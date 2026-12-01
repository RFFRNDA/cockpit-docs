# add_obstacle_document

Upload a document to one issue, from the issue's drawer in the Issues tab.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def add_obstacle_document(request, pk)
```

## Remarks

Same raw request.FILES shape as `add_material_document`: `.create()` skips`full_clean()`, so the validator runs through `rejected()`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |

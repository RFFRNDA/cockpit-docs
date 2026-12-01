# initialize_lifecycles

Give every element in `elements` that has no stage yet the stages of its category, in `order`.

## Definition

- **Type:** Function
- **Namespace:** `monitoring.models`

```python
def initialize_lifecycles(elements)
```

## Remarks

One read for which elements have stages, and one for the stages of the
categories still missing them. An element with no category, or a category
with no `CategoryStage` rows, gets none and is asked again on the next visit.`ShipElement.initialize_lifecycle` is the one-element case of this.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `elements` | - | - |

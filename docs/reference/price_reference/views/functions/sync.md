# sync

The page that starts a pull and shows how the last one went.

## Definition

- **Type:** Function
- **Namespace:** `price_reference.views`

```python
def sync(request)
```

## Remarks

A page of its own rather than a card on the search screen, and that is a
decision rather than a layout accident. The search screen is opened to read
from; a control that rewrites every row on it has no business sitting one
card away from the figures being read.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

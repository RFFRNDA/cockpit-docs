# urgent_chunk

One slice of the Overview's urgent-material list, plus where the next one starts.

## Definition

- **Type:** Function
- **Namespace:** `pinishi.views`

```python
def urgent_chunk(project, offset=0)
```

## Remarks

The whole list is scored on every call, since scores shift between requests.
ponytail: rescoring every plan per chunk; cache the scored list if chunks get slow.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `project` | - | - |
| `offset` | - | `0` |

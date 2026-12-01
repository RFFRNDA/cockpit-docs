# nav_intent

What the landing's intent bar shows for `q`: pages, projects, and visited pages, as JSON.

## Definition

- **Type:** Function
- **Namespace:** `ship_monitor.views`

```python
def nav_intent(request)
```

## Remarks

`enter=1` is sent when the person pressed Enter, and only then may the model be asked (`ship_monitor/intent.py`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

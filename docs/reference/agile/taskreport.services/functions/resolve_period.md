# resolve_period

(start, end, preset) from request params; a bad or reversed date falls back to the last two weeks.

## Definition

- **Type:** Function
- **Namespace:** `agile.taskreport.services`

```python
def resolve_period(params, today=None)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `params` | - | - |
| `today` | - | `None` |

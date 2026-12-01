# forget_visit

Remove one page from the person's own "Quick Access" band, as a browser's most-visited tile is removed.

## Definition

- **Type:** Function
- **Namespace:** `ship_monitor.views`

```python
def forget_visit(request)
```

## Remarks

Deletes their visits to that page, so it returns only if they keep opening it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

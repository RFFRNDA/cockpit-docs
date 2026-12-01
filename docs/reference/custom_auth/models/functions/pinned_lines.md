# pinned_lines

(action, effect) rows that resolve to `level` whatever the layers below say.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def pinned_lines(level)
```

## Remarks

For a scope set on its own on the Access Control page: it has to keep its
level when its module changes later, up or down, which the fewest-rows
answer of `lines_for_level` does not promise.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `level` | - | - |

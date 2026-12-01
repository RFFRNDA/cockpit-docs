# set_level

Rewrite this role's rows for `app_name` as the fewest that resolve to `level`.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def set_level(app_name, level, pin=False)
```

## Remarks

A level equal to what the key would resolve to without this role's own
rows for it (the parent's, or for a scope its module's) writes no row,
so the key keeps following. The only deny rows written are the ones
that narrow what is inherited. `pin` writes rows that hold `level`
even after what is inherited changes (`pinned_lines`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |
| `level` | - | - |
| `pin` | - | `False` |

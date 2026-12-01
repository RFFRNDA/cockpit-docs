# level_for

What this role, parent included, opens in `app_name`: a LEVEL_CHOICES value.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def level_for(app_name)
```

## Remarks

Resolved with `CustomUser._putuskan`, the same code `can()` uses, so
the matrix cannot show a level the middleware would not enforce. A
scope with no row of its own shows its module's level.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |

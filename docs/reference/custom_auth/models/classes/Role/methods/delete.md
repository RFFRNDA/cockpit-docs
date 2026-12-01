# delete

Refuse before touching anything when someone holds this role.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def delete(*args, **kwargs)
```

## Remarks

The relation is many-to-many, so nothing blocks the delete by itself,
and the through rows would vanish quietly along with the access they
carried. Checked here for `role.delete()`, and by the `pre_delete`
receiver below for a queryset or the admin's bulk delete.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `args` | - | `()` |
| `kwargs` | - | `{}` |

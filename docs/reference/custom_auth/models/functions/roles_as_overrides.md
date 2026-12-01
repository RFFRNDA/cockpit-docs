# roles_as_overrides

`roles` as the text of a `ROLE_MODULE_ACCESS_OVERRIDES` value: the inverse of `role_module_access`.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def roles_as_overrides(roles)
```

## Remarks

The caller links each role's parents and prefetches `permissions`, so no hop up a chain is a query.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `roles` | - | - |

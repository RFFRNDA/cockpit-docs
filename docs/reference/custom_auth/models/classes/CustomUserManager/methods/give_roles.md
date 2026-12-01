# give_roles

Add `roles` (codes or `Role` objects) to those `user` already holds.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUserManager`

```python
def give_roles(user, roles, entries=None)
```

## Remarks

For seeds and scripts outside this app, which may not touch `roles`
themselves. Unlike `create_user(roles=...)`, which sets them, this
keeps what the person holds and is safe to run again. `entries` is what
the caller writes for a role the database does not have yet (`Role.by_code`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |
| `roles` | - | - |
| `entries` | - | `None` |

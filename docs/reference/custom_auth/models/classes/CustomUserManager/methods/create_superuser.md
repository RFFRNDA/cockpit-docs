# create_superuser

Django's `createsuperuser` names no role, so the account is given the wildcard itself, as a grant on the person.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUserManager`

```python
def create_superuser(username, email=None, password=None, roles=(), **extra_fields)
```

## Remarks

No role is named: a database that has none still gets an account that can open Access Control and make them.
The grant is on the person's page like any other and stays until someone removes it there.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `username` | - | - |
| `email` | - | `None` |
| `password` | - | `None` |
| `roles` | - | `()` |
| `extra_fields` | - | `{}` |

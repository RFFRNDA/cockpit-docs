# create_user

Membuat akun pengguna baru dan hanya menetapkan roles yang diberikan secara eksplisit tanpa role bawaan.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUserManager`

```python
def create_user(username, email=None, password=None, roles=(), role_entries=None, **extra_fields)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `username` | - | - |
| `email` | - | `None` |
| `password` | - | `None` |
| `roles` | - | `()` |
| `role_entries` | - | `None` |
| `extra_fields` | - | `{}` |

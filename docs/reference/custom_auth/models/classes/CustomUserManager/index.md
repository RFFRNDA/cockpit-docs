# CustomUserManager

Manager that gives a new account the roles it names, and nothing it does not.

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `UserManager`

```python
class CustomUserManager
```

## Remarks

No roles means no access. That is the right answer for a form that forgot
to send the field: one once issued accounts that opened three PICM modules
without anyone asking for it.

A role is named by its `code` here, the seeding key: this is the one
place, with `ensure_roles` and `ensure_default_accounts`, that reads it.

## Methods

| Method | Description |
| :--- | :--- |
| [create_superuser](methods/create_superuser.md) | Django's `createsuperuser` names no role, so the account is given the wildcard itself, as a grant on the person. |
| [create_user](methods/create_user.md) | Membuat akun pengguna baru dan hanya menetapkan roles yang diberikan secara eksplisit tanpa role bawaan. |
| [give_roles](methods/give_roles.md) | Add `roles` (codes or `Role` objects) to those `user` already holds. |
| [holders](methods/holders.md) | Active people who can do `action` at `key` through its URLs, one at a time. |
| [holders_any](methods/holders_any.md) | Active people who can do `action` at at least one of `keys` through its URLs. |
| [preload_access](methods/preload_access.md) | Read what `can()` needs about all of `people` in four queries, not one UNION for each of them. |
| [whatsapp_reachable](methods/whatsapp_reachable.md) | Active people with a WhatsApp number: the ones a text can be sent to. |

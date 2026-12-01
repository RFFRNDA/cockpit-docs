# Methods (CustomUserManager)

| Method | Description |
| :--- | :--- |
| [create_superuser](create_superuser.md) | Django's `createsuperuser` names no role, so the account is given the wildcard itself, as a grant on the person. |
| [create_user](create_user.md) | Membuat akun pengguna baru dan hanya menetapkan roles yang diberikan secara eksplisit tanpa role bawaan. |
| [give_roles](give_roles.md) | Add `roles` (codes or `Role` objects) to those `user` already holds. |
| [holders](holders.md) | Active people who can do `action` at `key` through its URLs, one at a time. |
| [holders_any](holders_any.md) | Active people who can do `action` at at least one of `keys` through its URLs. |
| [preload_access](preload_access.md) | Read what `can()` needs about all of `people` in four queries, not one UNION for each of them. |
| [whatsapp_reachable](whatsapp_reachable.md) | Active people with a WhatsApp number: the ones a text can be sent to. |

# RolePermission

Satu baris kebijakan milik sebuah role.

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `PermissionLine`

```python
class RolePermission
```

## Remarks

Yang tidak ikut turun dari `PermissionLine` cuma field yang memang bukan
milik kebijakan: `expires_at` pada sebuah kebijakan tidak punya arti yang
bisa dijelaskan, dan `granted_by` pada kebijakan menyesatkan karena yang
menyimpannya bukan yang memberikannya kepada seseorang.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [audit_prefetch](attributes/audit_prefetch.md) | - |
| [role](attributes/role.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

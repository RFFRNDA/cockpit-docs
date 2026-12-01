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
| [audit_prefetch](attributes/audit_prefetch.md) | Tuple relasi ('role',) yang di-prefetch sebelum penghapusan cascade agar __str__ tetap terbaca saat pencatatan audit. |
| [role](attributes/role.md) | Relasi ForeignKey ke Role pemilik baris kebijakan izin ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model RolePermission berupa pengurutan (app, scope, action) dan constraint agar app tidak mengandung titik. |

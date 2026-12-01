# role_module_access

Jatah modul per role, dibaca dari setelan lingkungan `ROLE_MODULE_ACCESS_OVERRIDES` saja.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def role_module_access()
```

## Remarks

Kode tidak menyebut satu role pun: yang tertulis di env adalah jatah penuh
sebuah role, dan itulah default yang dibandingkan dengan baris di database.
Role yang tidak disebut env tidak punya default dan tidak tersentuh.

Perannya dua, dan keduanya sementara: bahan semai `ensure_roles`, dan
bahan penyusun role yang lahir saat `CustomUserManager` diminta menyebut
code-nya. Begitu rolenya ada di database, baris `RolePermission` yang menjawab.

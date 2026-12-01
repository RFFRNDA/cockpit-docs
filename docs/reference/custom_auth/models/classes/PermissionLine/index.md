# PermissionLine

Bentuk satu baris izin: modul apa, aksi apa, dibuka atau ditutup.

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `models.Model`

```python
class PermissionLine
```

## Remarks

Abstract, bukan tabel. Ia yang menjamin kebijakan sebuah role
(`RolePermission`) dan pengecualian untuk satu orang (`PermissionGrant`)
tidak bisa berbeda bentuknya, sehingga `CustomUser._putuskan` bisa
memutuskan keduanya dengan kode yang sama persis.

Bentuk yang ditolak: satu tabel `Permission` berisi hasil perkalian app x
action yang keduanya di-FK. Tabel semacam itu harus di-generate dan
disinkronkan tiap kali ada app baru, persis pekerjaan yang dilakukan Django
untuk `auth_permission` lengkap dengan penyakitnya (baris basi sesudah app
di-rename, baris hilang kalau sync-nya tidak jalan). `app_choices()`
menurunkan daftarnya dari sumbernya tiap kali dipanggil, jadi ia tidak bisa
basi.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action](attributes/action.md) | - |
| [app](attributes/app.md) | - |
| [effect](attributes/effect.md) | - |
| [key](attributes/key.md) | The row's key as code names it: 'pinishi.issues', or 'pinishi' for the whole module. |
| [scope](attributes/scope.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [by_key](methods/by_key.md) | `lines` as a map from key to the lines on it, in the order given: the shape `can()` reads. |
| [clean](methods/clean.md) | - |
| [key_fields](methods/key_fields.md) | Lookup kwargs for the rows on exactly `key`: `rows.filter(**PermissionLine.key_fields(key))`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

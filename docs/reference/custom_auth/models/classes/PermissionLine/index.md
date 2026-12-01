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
| [action](attributes/action.md) | Jenis aksi RBAC pada baris izin (view, add, change, delete, atau edit). |
| [app](attributes/app.md) | Nama modul aplikasi yang diatur baris izin, atau '*' untuk mencakup seluruh modul. |
| [effect](attributes/effect.md) | Efek baris izin berupa allow untuk membuka akses atau deny untuk menutup akses. |
| [key](attributes/key.md) | The row's key as code names it: 'pinishi.issues', or 'pinishi' for the whole module. |
| [scope](attributes/scope.md) | Nama sub-bagian atau tab di dalam modul, atau string kosong untuk berlaku bagi seluruh modul. |

## Methods

| Method | Description |
| :--- | :--- |
| [by_key](methods/by_key.md) | `lines` as a map from key to the lines on it, in the order given: the shape `can()` reads. |
| [clean](methods/clean.md) | Memvalidasi bahwa kombinasi app dan scope terdaftar di custom_auth.scopes apabila scope diisi. |
| [key_fields](methods/key_fields.md) | Lookup kwargs for the rows on exactly `key`: `rows.filter(**PermissionLine.key_fields(key))`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model abstrak PermissionLine dengan abstract = True agar tidak membentuk tabel database sendiri. |

# CustomUser

Model pengguna kustom turunan AbstractUser yang menyimpan relasi roles, atribut organisasi/kontak, serta logika resolusi izin RBAC dan status admin.

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `AbstractUser`

```python
class CustomUser
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [audit_prefetch](attributes/audit_prefetch.md) | Tuple relasi ('roles',) yang di-prefetch untuk get_additional_data sebelum penghapusan akun oleh audit.batch. |
| [department](attributes/department.md) | Keterangan deskriptif departemen asal pengguna pada struktur organisasi. |
| [directorate](attributes/directorate.md) | Keterangan deskriptif direktorat asal pengguna pada struktur organisasi. |
| [division](attributes/division.md) | Keterangan deskriptif divisi asal pengguna pada struktur organisasi. |
| [greeting_name](attributes/greeting_name.md) | How the landing addresses this person: "CEO Mr Djenod". The most senior post their roles give, their salutation, and their full name, or their username read as a name when none is filled. A part that is empty is left out: no post for a role that is none, no Mr or Ms unless declared. |
| [objects](attributes/objects.md) | Manager default CustomUser yang menggunakan CustomUserManager. |
| [role_ids](attributes/role_ids.md) | Primary keys of this person's roles, read with the rest of their access: no query of its own. |
| [role_label](attributes/role_label.md) | Names of this person's roles, for the screen: a label, never a condition. |
| [roles](attributes/roles.md) | Relasi ManyToMany ke Role yang menjadi sumber paket izin RBAC bawaan pengguna. |
| [salutation](attributes/salutation.md) | Gelar sapaan pengguna (Mr atau Ms) yang ditetapkan administrator untuk pembentukan greeting_name. |
| [whatsapp_number](attributes/whatsapp_number.md) | Nomor WhatsApp pribadi pengguna dalam format '62...' yang divalidasi dengan WHATSAPP_NUMBER untuk pengiriman notifikasi. |

## Methods

| Method | Description |
| :--- | :--- |
| [can](methods/can.md) | Boleh melakukan `action` di app ini? |
| [forget_access](methods/forget_access.md) | Drop what was read about this person's access, so the next question reads it again. |
| [get_additional_data](methods/get_additional_data.md) | What `auditlog` keeps on each row of this person: the roles held when the row was written. The delete row reads it before the delete removes them (`audit.batch`), so it says what the person held when they went. |
| [has_app_access](methods/has_app_access.md) | Boleh membuka app ini. |
| [has_perm](methods/has_perm.md) | Django's `app.verb_model` permission; for the wildcard holder it is answered by `can()`. |
| [has_write_access](methods/has_write_access.md) | Boleh mengubah data di app ini, bukan cuma membacanya. |
| [held_role_chain](methods/held_role_chain.md) | Subquery of the ids of the roles this person holds and every role above them, at any depth. |
| [is_given](methods/is_given.md) | A row on exactly `key` allows `action`: the module and the wildcard do not count. |
| [level_for](methods/level_for.md) | Effective level in `app_name`, grants included: a LEVEL_CHOICES value. |
| [refresh_admin_flags](methods/refresh_admin_flags.md) | Write `is_staff` and `is_superuser` to what `can()` says. |
| [role_level_for](methods/role_level_for.md) | The level this user's role alone gives, before any grant. |
| [set_override](methods/set_override.md) | Replace this user's active grants for `app_name` with the fewest that resolve to `level` on top of their role. |

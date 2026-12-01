# Role

Peran yang dipegang seseorang, beserta jatah modulnya.

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `models.Model`

```python
class Role
```

## Remarks

Baris database, bukan nilai enum di kode: itu yang membuat "Div Head
Keuangan" dan "Div Head SCM" bisa punya jatah berbeda tanpa satu pun
deploy. Sebelum bentuk ini ada, keduanya memakai baris permission yang
persis sama, dan sekali waktu `finance` diberikan ke semua div head lalu
dicabut lagi dari semuanya karena tidak ada cara memisahkannya.
`parent` menjawab satu kebutuhan saja: tidak mengetik ulang puluhan baris
yang mirip. "PMT" memegang jatah dasarnya, "PME" cukup menuliskan bedanya.
Yang **tidak** dijawabnya struktur organisasi; direktorat, divisi, dan
departemen di `CustomUser` tetap keterangan deskriptif yang tidak dibaca
pemeriksaan akses mana pun.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | Kode slug unik huruf kecil dengan garis bawah tanpa tanda hubung sebagai pengenal role bagi environment dan script. |
| [description](attributes/description.md) | Keterangan peruntukan role sebagai panduan bagi pengelola saat menetapkan role kepada pengguna. |
| [name](attributes/name.md) | Nama label role yang ditampilkan kepada pengguna pada daftar akun dan panel Access Control. |
| [parent](attributes/parent.md) | Relasi ForeignKey rekursif ke Role induk yang kebijakan izinnya diwarisi oleh role ini. |
| [position](attributes/position.md) | Relasi ForeignKey opsional ke Position yang disematkan pada sapaan pemegang role ini. |

## Methods

| Method | Description |
| :--- | :--- |
| [apply_entry](methods/apply_entry.md) | Write this role's rows from an entry in either shape and re-derive its holders' admin columns. |
| [below_sql](methods/below_sql.md) | Subquery of the ids `seeds` (a SELECT of role ids) names and of every role under them, at any depth. |
| [by_code](methods/by_code.md) | The role with this `code`, born from the env entry, or from `entries[code]`, when its row is not there yet. |
| [cache_lines](methods/cache_lines.md) | Keep `lines` (this role's rows) as the map `decide_key` reads, and return it: the one writer of `_line_cache`. |
| [clean](methods/clean.md) | A role cannot inherit from itself, or from a role below it. |
| [copy_levels_from](methods/copy_levels_from.md) | Give this role the levels `source` resolves to, module by module. |
| [dari_jatah](methods/dari_jatah.md) | Buat role beserta baris izinnya dari satu entri jatah modul. |
| [decide](methods/decide.md) | True, False, or None when neither this role nor its parent says anything. |
| [decide_key](methods/decide_key.md) | True, False, or None for exactly `key`: this role first, then its parent. |
| [delete](methods/delete.md) | Refuse before touching anything when someone holds this role. |
| [duplicate_from](methods/duplicate_from.md) | Make this new role a copy of `source`: its levels, and what other apps keep on a role (`role_duplicated`). |
| [follow](methods/follow.md) | Drop this role's own rows for `app_name`, so it resolves from its parent or module. |
| [follow_rename](methods/follow_rename.md) | Move the role `old_code` to the code `RENAMED_ROLES` gives it, or fold it into the role that has it. |
| [follows](methods/follows.md) | No row in this role or its parent names `app_name`: a scope resolves from its module. |
| [induk_dari_jatah](methods/induk_dari_jatah.md) | Role induk yang disebut kunci `parent` sebuah jatah, atau None. |
| [ke_jatah](methods/ke_jatah.md) | This role as an entry of `ROLE_MODULE_ACCESS_OVERRIDES`: inverse of `dari_jatah`. |
| [level_for](methods/level_for.md) | What this role, parent included, opens in `app_name`: a LEVEL_CHOICES value. |
| [lines_for](methods/lines_for.md) | Baris izin role ini untuk satu app. |
| [merge_into](methods/merge_into.md) | Give `target` this role's holders and the levels it opens that `target` does not, then delete this role. |
| [on_cycle](methods/on_cycle.md) | Codes, sorted, of the roles that reach themselves through `parent`. |
| [rantai](methods/rantai.md) | This role, then its parent, then that one's parent, and so on: most specific first. |
| [resync_holders](methods/resync_holders.md) | Re-derive `is_staff`/`is_superuser` of everyone this role's rows reach. |
| [rewriting](methods/rewriting.md) | Rewrite several cells of this role and re-derive its holders' columns once, at the end. |
| [save](methods/save.md) | Menjalankan validasi anti-siklus clean() bila parent berubah sebelum menyimpan instance Role ke database. |
| [set_level](methods/set_level.md) | Rewrite this role's rows for `app_name` as the fewest that resolve to `level`. |
| [with_descendants](methods/with_descendants.md) | The primary key of each role in `pks` that exists, and of every role below them, at any depth. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model Role untuk mengurutkan daftar role berdasarkan name. |

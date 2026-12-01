# custom_auth

## `custom_auth.models`

### Ringkasan Modul

| Class | Ringkasan |
| :--- | :--- |
| `CustomUser` | - |
| `CustomUserManager` | Manager that gives a new account the roles it names, and nothing it does not. |
| `PermissionGrant` | Satu baris = satu pemberian atau pencabutan akses untuk satu orang. |
| `PermissionGrantQuerySet` | - |
| `PermissionLine` | Bentuk satu baris izin: modul apa, aksi apa, dibuka atau ditutup. |
| `Position` | A post in the company's structure, as its holder is addressed by it: "CEO", "Head of Treasury". |
| `Role` | Peran yang dipegang seseorang, beserta jatah modulnya. |
| `RolePermission` | Satu baris kebijakan milik sebuah role. |
| `Salutation` | - |
| `UsernameWord` | A word of usernames that is not a person's name: a post (`kadiv`), a unit (`sc`), an abbreviation (`adm`). |

| Function | Ringkasan |
| :--- | :--- |
| `app_choices` | Nama app yang bisa disebut sebuah baris izin. |
| `clean_username` | A username read as a name: `heru_wibowo` is "Heru Wibowo", `coo_rosa` "Rosa", and `kadiv_legal` "Kadiv Legal", |
| `current_role_code` | The code a role is known by today: a retired code is redirected, and `-` becomes `_`. |
| `holds_in_module` | `user` holds `key` at `action` and the module that owns `key` at View. |
| `lines_for_level` | (action, effect) rows one layer needs so that, over a layer resolving to |
| `module_choices` | The modules a permission row can name, and '*': `app_choices()` without its scopes. |
| `normalize_whatsapp_number` | `0812-3456-7890`, `+62 812...`, atau `812...` jadi `62812...`. |
| `permission_keys` | Keys asked for `app_name`, most specific first: 'pinishi.issues' -> itself, its module, then '*'. |
| `pinned_lines` | (action, effect) rows that resolve to `level` whatever the layers below say. |
| `ringkasan_akses` | Akses `user` ke tiap modul, beserta asal jawabannya. |
| `role_module_access` | Jatah modul per role, dibaca dari setelan lingkungan `ROLE_MODULE_ACCESS_OVERRIDES` saja. |
| `roles_as_overrides` | `roles` as the text of a `ROLE_MODULE_ACCESS_OVERRIDES` value: the inverse of `role_module_access`. |
| `scope_choices` | Names of the registered scopes: which module each belongs to is checked by `PermissionLine.clean`. |
| `split_key` | ('pinishi', 'issues') for 'pinishi.issues', ('pinishi', '') for 'pinishi': a key as its two columns. |
| `with_legacy_keys` | An entry of `ROLE_MODULE_ACCESS_OVERRIDES` with the `admin_panel` flag turned into its scope. |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `ACCESS_CHUNK` | - | - |
| `ACTION_ADD` | - | - |
| `ACTION_CHANGE` | - | - |
| `ACTION_CHOICES` | - | - |
| `ACTION_DELETE` | - | - |
| `ACTION_EDIT` | - | - |
| `ACTION_RANK` | - | - |
| `ACTION_VIEW` | - | - |
| `DENY_RANK` | - | - |
| `EFFECT_ALLOW` | - | - |
| `EFFECT_CHOICES` | - | - |
| `EFFECT_DENY` | - | - |
| `FOLDS_AS_SCOPES` | - | - |
| `JATAH_ALLOW_KEYS` | - | - |
| `JATAH_DENY_KEYS` | - | - |
| `LEVEL_CHOICES` | - | - |
| `LEVEL_NONE` | - | - |
| `LEVEL_RANK` | - | - |
| `MODULES` | - | - |
| `NARROWING_DENY` | - | - |
| `RENAMED_ROLES` | - | - |
| `RINGKAS_LEVEL` | - | - |
| `WHATSAPP_NUMBER` | - | - |
| `WILDCARD` | - | - |
| `role_duplicated` | - | - |
| `role_merged` | - | - |

### `class custom_auth.models.CustomUser`

```python
class CustomUser
```

**Bases:** `AbstractUser`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `audit_prefetch` | - | - |
| `department` | - | - |
| `directorate` | - | - |
| `division` | - | - |
| `greeting_name` | - | How the landing addresses this person: "CEO Mr Djenod". The most senior post their roles give, their |
| `objects` | - | - |
| `role_ids` | - | Primary keys of this person's roles, read with the rest of their access: no query of its own. |
| `role_label` | - | Names of this person's roles, for the screen: a label, never a condition. |
| `roles` | - | - |
| `salutation` | - | - |
| `whatsapp_number` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `can` | Boleh melakukan `action` di app ini? |
| `forget_access` | Drop what was read about this person's access, so the next question reads it again. |
| `get_additional_data` | What `auditlog` keeps on each row of this person: the roles held when the row was written. The delete row |
| `has_app_access` | Boleh membuka app ini. |
| `has_perm` | Django's `app.verb_model` permission; for the wildcard holder it is answered by `can()`. |
| `has_write_access` | Boleh mengubah data di app ini, bukan cuma membacanya. |
| `held_role_chain` | Subquery of the ids of the roles this person holds and every role above them, at any depth. |
| `is_given` | A row on exactly `key` allows `action`: the module and the wildcard do not count. |
| `level_for` | Effective level in `app_name`, grants included: a LEVEL_CHOICES value. |
| `refresh_admin_flags` | Write `is_staff` and `is_superuser` to what `can()` says. |
| `role_level_for` | The level this user's role alone gives, before any grant. |
| `set_override` | Replace this user's active grants for `app_name` with the fewest that |

##### `can`

```python
def can(app_name, action=ACTION_VIEW)
```

Boleh melakukan `action` di app ini?

Tiga lapisan, dari yang paling khusus ke yang paling umum. Lapisan
yang punya jawaban menghentikan pencarian; lapisan yang diam meneruskan
pertanyaannya ke bawah:

    PermissionGrant milik user ini
      -> RolePermission milik semua role yang dipegangnya,
         masing-masing bersama role induknya

Diam artinya "tidak menyebut app ini", bukan "menolak". Itu yang
membuat sebuah varian bisa mencabut satu modul dari induknya tanpa
ikut mewarisi ulang seluruh sisanya.

Di dalam satu lapisan, **`deny` menang atas `allow`**. Itu bukan
selera: pencabutan akses yang bisa dikalahkan pemberian yang datang
belakangan bukan pencabutan sama sekali. Yang lebih sempit juga menang
atas yang lebih luas -- `deny view` menutup sekalian `edit`, sedangkan
`deny edit` menyisakan halamannya tetap terbaca. Antar role tidak ada
urutan: satu Deny di salah satunya menutup, selain itu satu Allow membuka.

`app_name` may be a scope ('pinishi.issues'). Each key is asked
through all layers before the next, broader one is: the scope, its
module, then the wildcard. So a row on the scope beats a per-user
grant on the whole module, and a deny on a module narrows a role that
holds the wildcard.

##### `forget_access`

```python
def forget_access()
```

Drop what was read about this person's access, so the next question reads it again.

##### `get_additional_data`

```python
def get_additional_data()
```

What `auditlog` keeps on each row of this person: the roles held when the row was written. The delete row
reads it before the delete removes them (`audit.batch`), so it says what the person held when they went.

##### `has_app_access`

```python
def has_app_access(app_name)
```

Boleh membuka app ini.

Pembungkus tipis `can(app, 'view')`, dan sengaja dipertahankan: yang
memanggilnya `AppAccessMiddleware`, filter template, `landing_nav`, dan
`ship_monitor/media.py`. Semuanya ikut menghitung grant tanpa satu pun
call site perlu disisir.

##### `has_perm`

```python
def has_perm(perm, obj=None)
```

Django's `app.verb_model` permission; for the wildcard holder it is answered by `can()`.

Holding the wildcard row used to mean `is_superuser`, which answers
every permission before asking anything. Now the verb is asked of the
app's own key, so a deny written on a module narrows the wildcard in
Django's admin the way it does on every other screen.

A codename that is not one of the four standard verbs asks for every
write, the strictest answer.

Everyone else keeps Django's own answer (the permissions set on the
account, which no screen here edits), except that a stale
`is_superuser` column must not stand in for a wildcard that is gone.

##### `has_write_access`

```python
def has_write_access(app_name)
```

Boleh mengubah data di app ini, bukan cuma membacanya.

Every write, delete included. A role holding only add or change fails
this on purpose: the callers are view-level gates that do not say
which write they guard, so the narrower level must not pass them.

##### `held_role_chain`

```python
def held_role_chain()
```

Subquery of the ids of the roles this person holds and every role above them, at any depth.

What `can()` reads, and what a page that follows a person's roles reads (the landing's Quick Access
band, `ship_monitor.models.QuickAccessPin`), so a variant of a role answers as its parent does.

UNION, not UNION ALL, drops an id met twice, so a parent cycle written around the checks
ends the walk where `rantai` ends it.

##### `is_given`

```python
def is_given(key, action=ACTION_VIEW)
```

A row on exactly `key` allows `action`: the module and the wildcard do not count.

The first step of `can()` and nothing more, so for a restricted scope
it says "this person was given it", where `can()` also says yes to
whoever holds `*`. Used by `CustomUserManager.holders(wildcard=False)`.

##### `level_for`

```python
def level_for(app_name)
```

Effective level in `app_name`, grants included: a LEVEL_CHOICES value.

##### `refresh_admin_flags`

```python
def refresh_admin_flags()
```

Write `is_staff` and `is_superuser` to what `can()` says.

Django reads both columns in places this code does not reach, so they
stay; this is their only writer. `is_staff` is the admin panel scope,
`is_superuser` the wildcard. Called wherever the answer can change:
roles of a person, rows of a role, grants of a person. A grant that
runs out by the clock changes nothing that is written, so the columns
lag it until the next write; `can()`, `has_perm()` and the admin
login gate are asked live and do not.

##### `role_level_for`

```python
def role_level_for(app_name)
```

The level this user's role alone gives, before any grant.

##### `set_override`

```python
def set_override(app_name, level, granted_by, reason='', expires_at=None)
```

Replace this user's active grants for `app_name` with the fewest that
resolve to `level` on top of their role.

Active grants are deleted rather than stacked: a live deny outranks any
allow added after it, so stacking would leave the new level unreached.
Expired grants stay, as the record of what was once given.

What they sit on is read after the delete, not from the role alone: a
scope override sits on the user's own module grant when there is one.

### `class custom_auth.models.CustomUserManager`

```python
class CustomUserManager
```

**Bases:** `UserManager`

Manager that gives a new account the roles it names, and nothing it does not.

No roles means no access. That is the right answer for a form that forgot
to send the field: one once issued accounts that opened three PICM modules
without anyone asking for it.

A role is named by its `code` here, the seeding key: this is the one
place, with `ensure_roles` and `ensure_default_accounts`, that reads it.

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `create_superuser` | Django's `createsuperuser` names no role, so the account is given the wildcard itself, as a grant on the person. |
| `create_user` | - |
| `give_roles` | Add `roles` (codes or `Role` objects) to those `user` already holds. |
| `holders` | Active people who can do `action` at `key` through its URLs, one at a time. |
| `holders_any` | Active people who can do `action` at at least one of `keys` through its URLs. |
| `preload_access` | Read what `can()` needs about all of `people` in four queries, not one UNION for each of them. |
| `whatsapp_reachable` | Active people with a WhatsApp number: the ones a text can be sent to. |

##### `create_superuser`

```python
def create_superuser(username, email=None, password=None, roles=(), **extra_fields)
```

Django's `createsuperuser` names no role, so the account is given the wildcard itself, as a grant on the person.

No role is named: a database that has none still gets an account that can open Access Control and make them.
The grant is on the person's page like any other and stays until someone removes it there.

##### `create_user`

```python
def create_user(username, email=None, password=None, roles=(), role_entries=None, **extra_fields)
```

##### `give_roles`

```python
def give_roles(user, roles, entries=None)
```

Add `roles` (codes or `Role` objects) to those `user` already holds.

For seeds and scripts outside this app, which may not touch `roles`
themselves. Unlike `create_user(roles=...)`, which sets them, this
keeps what the person holds and is safe to run again. `entries` is what
the caller writes for a role the database does not have yet (`Role.by_code`).

##### `holders`

```python
def holders(key, action=ACTION_VIEW, wildcard=True)
```

Active people who can do `action` at `key` through its URLs, one at a time.

A scope is reached only through its module, so a person counts only
when the module opens as well as the scope: the same two questions
`AppAccessMiddleware` asks in the same order. A grant on a scope
whose module is shut would otherwise be counted as someone who can
use it, and is not.

A generator, so asking "is there anyone" stops at the first. It asks
each person `can()` rather than re-deriving the answer from rows: the
list can then never disagree with what is enforced.

`wildcard=False` leaves out whoever holds `key` only through `*`
(`CustomUser.is_given`). That is the list for who takes part in
something, as opposed to who may act: full access lets a person step
in, but it should not give them a column on every payment batch.

Only people with a row that names one of the keys asked are looked at:
nobody else can get a yes, and asking every account one by one cost a
query each on a page that lists the holders.

##### `holders_any`

```python
def holders_any(keys, action=ACTION_VIEW, wildcard=True)
```

Active people who can do `action` at at least one of `keys` through its URLs.

`holders` for several keys at once: who is told about an event that
any of a few capabilities act on, and who a demo may offer to be. A
person counts for a key under the same two questions as in `holders`:
the module opens, and the key passes (and, with `wildcard=False`, is
held by a row that names it).

Only people with a row on a key `can()` would look at for `key` are
asked. That is the whole list of candidates, not a shortcut: an allow
can only come from a row on the key itself, its module (unless the
scope is restricted) or the wildcard, so everyone else answers False
without being asked. The module is a second condition on those
candidates, not a way into the list: a module that thousands of
accounts hold (an investors' module) would otherwise make every one of
them a candidate for a scope only a few were given. Asking all active
accounts costs one query each, and this runs on every notification sent
to a desk.

##### `preload_access`

```python
def preload_access(people)
```

Read what `can()` needs about all of `people` in four queries, not one UNION for each of them.

Fills the same two caches `CustomUser._load_access` fills for one person, from the same rows, so a
person read here answers exactly as one read alone. A list that asks `can()` or `role_label` of many
people (the holders of a scope, the choices of the persona switch) calls this first. A person whose
access was already read is left as it is; the instances live as long as the request that made them.

Rows become the caches in `_grants_by_key` and `_role_shells`, shared with `_load_access`.

The grants and the roles held come per person; the roles themselves are one small table, read whole,
and the rows are read only for the roles any of them holds and the ones above (walked with `Role.rantai`,
in Python). The Role table is read whole, so that read grows with the roles, not with the people.

# DEBT: `_load_access` still fetches one person's rows in one UNION, where this takes four queries for
# one person or many. Whether this path alone is cheap enough for a single person (four round trips
# against one) needs measuring on Postgres, which this VM cannot reach. Measured there, `_load_access`
# calls this with one person and its UNION goes.

##### `whatsapp_reachable`

```python
def whatsapp_reachable()
```

Active people with a WhatsApp number: the ones a text can be sent to.

`inbox.api.texted` narrows it to who has not switched a kind off.

### `class custom_auth.models.PermissionGrant`

```python
class PermissionGrant
```

**Bases:** `PermissionLine`

Satu baris = satu pemberian atau pencabutan akses untuk satu orang.

Lapisan paling atas: role menentukan jatah bawaan, baris di sini yang
menimpanya per user. Itu yang menutup alasan terbesar orang dijadikan
pemegang akses penuh selama ini -- butuh satu modul di luar jatah rolenya,
dan satu-satunya pilihan yang ada adalah memberi segalanya.

Baris kembar sengaja **tidak** dilarang lewat unique constraint. Pemberian
yang sama bisa terjadi dua kali dengan pemberi dan alasan yang berbeda, dan
riwayat itu justru yang ingin disimpan; resolusinya sendiri tidak
terganggu, karena `deny` selalu menang dan dari `allow` yang diambil selalu
yang paling luas.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `audit_prefetch` | - | - |
| `expires_at` | - | - |
| `granted_at` | - | - |
| `granted_by` | - | - |
| `objects` | - | - |
| `reason` | - | - |
| `user` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `delete` | - |
| `masih_berlaku` | Belum lewat `expires_at`. Grant tanpa masa berlaku selalu True. Pasangan Python dari `PermissionGrantQuerySet.live`. |
| `save` | - |

##### `delete`

```python
def delete(*args, **kwargs)
```

##### `masih_berlaku`

```python
def masih_berlaku(sekarang=None)
```

Belum lewat `expires_at`. Grant tanpa masa berlaku selalu True. Pasangan Python dari `PermissionGrantQuerySet.live`.

##### `save`

```python
def save(*args, **kwargs)
```

### `class custom_auth.models.PermissionGrantQuerySet`

```python
class PermissionGrantQuerySet
```

**Bases:** `models.QuerySet`

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `delete` | Delete, then re-derive the admin columns of everyone who lost a row. |
| `live` | The grants not yet expired: the ones `can()` reads. Expired ones stay as the record of what was given. |

##### `delete`

```python
def delete()
```

Delete, then re-derive the admin columns of everyone who lost a row.

A queryset delete never calls `PermissionGrant.delete`, which is where
that happens for one row. The admin's "delete selected" is one.

##### `live`

```python
def live()
```

The grants not yet expired: the ones `can()` reads. Expired ones stay as the record of what was given.

### `class custom_auth.models.PermissionLine`

```python
class PermissionLine
```

**Bases:** `models.Model`

Bentuk satu baris izin: modul apa, aksi apa, dibuka atau ditutup.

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

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `action` | - | - |
| `app` | - | - |
| `effect` | - | - |
| `key` | - | The row's key as code names it: 'pinishi.issues', or 'pinishi' for the whole module. |
| `scope` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `by_key` | `lines` as a map from key to the lines on it, in the order given: the shape `can()` reads. |
| `clean` | - |
| `key_fields` | Lookup kwargs for the rows on exactly `key`: `rows.filter(**PermissionLine.key_fields(key))`. |

##### `by_key`

```python
def by_key(lines)
```

`lines` as a map from key to the lines on it, in the order given: the shape `can()` reads.

##### `clean`

```python
def clean()
```

##### `key_fields`

```python
def key_fields(key)
```

Lookup kwargs for the rows on exactly `key`: `rows.filter(**PermissionLine.key_fields(key))`.

### `class custom_auth.models.Position`

```python
class Position
```

**Bases:** `models.Model`

A post in the company's structure, as its holder is addressed by it: "CEO", "Head of Treasury".

Not a role: a role is a package of module rights, and only some roles are posts (a Developer or a Superadmin
is none). A role points to the post it gives; several roles may give the same one.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `name` | - | - |
| `rank` | - | - |

### `class custom_auth.models.Role`

```python
class Role
```

**Bases:** `models.Model`

Peran yang dipegang seseorang, beserta jatah modulnya.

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

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `code` | - | - |
| `description` | - | - |
| `name` | - | - |
| `parent` | - | - |
| `position` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `apply_entry` | Write this role's rows from an entry in either shape and re-derive its holders' admin columns. |
| `below_sql` | Subquery of the ids `seeds` (a SELECT of role ids) names and of every role under them, at any depth. |
| `by_code` | The role with this `code`, born from the env entry, or from `entries[code]`, when its row is not there yet. |
| `cache_lines` | Keep `lines` (this role's rows) as the map `decide_key` reads, and return it: the one writer of `_line_cache`. |
| `clean` | A role cannot inherit from itself, or from a role below it. |
| `copy_levels_from` | Give this role the levels `source` resolves to, module by module. |
| `dari_jatah` | Buat role beserta baris izinnya dari satu entri jatah modul. |
| `decide` | True, False, or None when neither this role nor its parent says anything. |
| `decide_key` | True, False, or None for exactly `key`: this role first, then its parent. |
| `delete` | Refuse before touching anything when someone holds this role. |
| `duplicate_from` | Make this new role a copy of `source`: its levels, and what other apps keep on a role (`role_duplicated`). |
| `follow` | Drop this role's own rows for `app_name`, so it resolves from its parent or module. |
| `follow_rename` | Move the role `old_code` to the code `RENAMED_ROLES` gives it, or fold it into the role that has it. |
| `follows` | No row in this role or its parent names `app_name`: a scope resolves from its module. |
| `induk_dari_jatah` | Role induk yang disebut kunci `parent` sebuah jatah, atau None. |
| `ke_jatah` | This role as an entry of `ROLE_MODULE_ACCESS_OVERRIDES`: inverse of `dari_jatah`. |
| `level_for` | What this role, parent included, opens in `app_name`: a LEVEL_CHOICES value. |
| `lines_for` | Baris izin role ini untuk satu app. |
| `merge_into` | Give `target` this role's holders and the levels it opens that `target` does not, then delete this role. |
| `on_cycle` | Codes, sorted, of the roles that reach themselves through `parent`. |
| `rantai` | This role, then its parent, then that one's parent, and so on: most specific first. |
| `resync_holders` | Re-derive `is_staff`/`is_superuser` of everyone this role's rows reach. |
| `rewriting` | Rewrite several cells of this role and re-derive its holders' columns once, at the end. |
| `save` | - |
| `set_level` | Rewrite this role's rows for `app_name` as the fewest that resolve to `level`. |
| `with_descendants` | The primary key of each role in `pks` that exists, and of every role below them, at any depth. |

##### `apply_entry`

```python
def apply_entry(jatah)
```

Write this role's rows from an entry in either shape and re-derive its holders' admin columns.

An entry with `permissions` is written key by key: each key gets what `set_level` would write for
it, the fewest rows over the parent. Keys go in sorted order, so `*` and a module come before its
scopes and a scope that follows its module is decided over the module's new level. A key nobody
owns, or a value its key refuses, writes nothing (`permission_map.levels_of`), so that key follows
the parent (or is shut, with none). Rows for keys the map does not name are not touched.

`none` is pinned: it leaves a deny row even where nothing opens the key, as the `deny_*` lists did,
so a person who holds this role and another one that opens the key is still shut out of it.

An entry without `permissions` is written from the legacy lists by `_legacy_rows`; the lists next to
a `permissions` key are ignored. The caller deletes the rows the entry replaces (`ensure_roles
--sync` does).

##### `below_sql`

```python
def below_sql(seeds, params=())
```

Subquery of the ids `seeds` (a SELECT of role ids) names and of every role under them, at any depth.

UNION, not UNION ALL, drops an id met twice, so a cycle written around the checks ends the walk.

##### `by_code`

```python
def by_code(code, entries=None)
```

The role with this `code`, born from the env entry, or from `entries[code]`, when its row is not there yet.

What a role is born with is only what is written for it, so a mistyped
code fails here instead of issuing an empty role named after the typo.
`entries` is what a caller that makes its own roles (a demo seed) writes
for them; an entry of the env under the same code wins, and a parent is
made first. In a database that is in use the second branch never runs:
the row exists since `ensure_roles`.

##### `cache_lines`

```python
def cache_lines(lines)
```

Keep `lines` (this role's rows) as the map `decide_key` reads, and return it: the one writer of `_line_cache`.

##### `clean`

```python
def clean()
```

A role cannot inherit from itself, or from a role below it.

Depth is not limited: the level of a key always comes from the
nearest role in `rantai()` that has a row for it, so a longer chain
names no more sources than a short one.

This cannot be a `CheckConstraint`: it reads other rows (the parent's
own parent, and so on), which a CHECK in Postgres may not. `save`
calls it too, so a role written outside a form is held to it.

##### `copy_levels_from`

```python
def copy_levels_from(source)
```

Give this role the levels `source` resolves to, module by module.

Levels, not rows: copying rows would also copy what `source` inherits
from its own parent as if this role had written it. Keys come sorted,
so a module is copied before its scopes and a scope that follows its
module in `source` writes nothing here either.

##### `dari_jatah`

```python
def dari_jatah(code, jatah, building=())
```

Buat role beserta baris izinnya dari satu entri jatah modul.

Bentuk dict itu diterjemahkan jadi baris lewat `_write_entry` (juga
dipakai `apply_entry` untuk `ensure_roles --sync`). Yang memanggil
`dari_jatah` adalah `ensure_roles` dan setter `CustomUser.role`, dan
keduanya harus menghasilkan role yang persis sama supaya role yang lahir
di tes tidak berbeda dari yang lahir saat deploy.

`building` is the codes being made above this one, so a setting whose
parents lead back to a role in it fails instead of recursing without end.

##### `decide`

```python
def decide(app_name, diminta)
```

True, False, or None when neither this role nor its parent says anything.

Same order as the role layers of `CustomUser.can()`: the scope through
the whole chain, then its module.

##### `decide_key`

```python
def decide_key(key, diminta)
```

True, False, or None for exactly `key`: this role first, then its parent.

##### `delete`

```python
def delete(*args, **kwargs)
```

Refuse before touching anything when someone holds this role.

The relation is many-to-many, so nothing blocks the delete by itself,
and the through rows would vanish quietly along with the access they
carried. Checked here for `role.delete()`, and by the `pre_delete`
receiver below for a queryset or the admin's bulk delete.

##### `duplicate_from`

```python
def duplicate_from(source)
```

Make this new role a copy of `source`: its levels, and what other apps keep on a role (`role_duplicated`).

Only Duplicate does this. Copying levels over an existing role (`copy_levels_from` alone) leaves what other
apps keep on it as it is.

##### `follow`

```python
def follow(app_name)
```

Drop this role's own rows for `app_name`, so it resolves from its parent or module.

##### `follow_rename`

```python
def follow_rename(old_code, rename=None)
```

Move the role `old_code` to the code `RENAMED_ROLES` gives it, or fold it into the role that has it.

`rename` is `(new code, old label)` for a code that is not in `RENAMED_ROLES`, such as
a panel-made code with a hyphen. Returns `RENAMED`, `MERGED`, `KEPT`, or None when no
such role exists. It never raises over the data it finds: a deploy step must not fail
on what people hold.

##### `follows`

```python
def follows(app_name)
```

No row in this role or its parent names `app_name`: a scope resolves from its module.

##### `induk_dari_jatah`

```python
def induk_dari_jatah(jatah, building=())
```

Role induk yang disebut kunci `parent` sebuah jatah, atau None.

Diacu lewat `code`, bukan `name`, karena `name` boleh diganti di panel.
Induk yang barisnya belum ada dibuat dari jatahnya sendiri, supaya
role varian tidak bergantung pada urutan penyemaian.

##### `ke_jatah`

```python
def ke_jatah()
```

This role as an entry of `ROLE_MODULE_ACCESS_OVERRIDES`: inverse of `dari_jatah`.

`permissions` names each key the role has rows for, at the level it ends with once the parent is
counted. A key that only follows its parent or module is left out, as it was written.

##### `level_for`

```python
def level_for(app_name)
```

What this role, parent included, opens in `app_name`: a LEVEL_CHOICES value.

Resolved with `CustomUser._putuskan`, the same code `can()` uses, so
the matrix cannot show a level the middleware would not enforce. A
scope with no row of its own shows its module's level.

##### `lines_for`

```python
def lines_for(app_name)
```

Baris izin role ini untuk satu app.

Seluruh barisnya diambil sekali lalu disimpan di instance-nya. Halaman
landing menanyakan aksesnya sekali untuk tiap kartu, dua puluh kali
dalam satu render, dan tanpa cache ini tiap kartu jadi satu query
sendiri. Umurnya tidak perlu diatur: instance rolenya menggantung di
instance user, yang dibuat ulang tiap request.

##### `merge_into`

```python
def merge_into(target)
```

Give `target` this role's holders and the levels it opens that `target` does not, then delete this role.

The wider level wins, key by key. A key where `target` has a deny of
its own is left alone, since a deny is not outvoted. Returns
`(carried, skipped)`: the `{key: level}` written to `target`, and the
keys left alone for that reason.

ponytail: levels are carried, not rows, so a deny that only this role
holds is dropped with it. Copy the rows if such a role is ever merged.

##### `on_cycle`

```python
def on_cycle()
```

Codes, sorted, of the roles that reach themselves through `parent`.

`save` refuses to write a cycle, so these came in around it (an
`update`, a bulk write, two saves at the same moment).

##### `rantai`

```python
def rantai()
```

This role, then its parent, then that one's parent, and so on: most specific first.

A cycle (which `save` refuses) ends at the first role met twice, so
a row written around the checks cannot make an access question loop.

##### `resync_holders`

```python
def resync_holders()
```

Re-derive `is_staff`/`is_superuser` of everyone this role's rows reach.

Its own holders, and the holders of every role below it, which read
these rows through `parent`. The columns are Django's to read; see
`CustomUser.refresh_admin_flags`.

##### `rewriting`

```python
def rewriting()
```

Rewrite several cells of this role and re-derive its holders' columns once, at the end.

Each cell would otherwise walk every holder of the role (and of its
variants) by itself, which is a query or two per person per cell.

##### `save`

```python
def save(*args, **kwargs)
```

##### `set_level`

```python
def set_level(app_name, level, pin=False)
```

Rewrite this role's rows for `app_name` as the fewest that resolve to `level`.

A level equal to what the key would resolve to without this role's own
rows for it (the parent's, or for a scope its module's) writes no row,
so the key keeps following. The only deny rows written are the ones
that narrow what is inherited. `pin` writes rows that hold `level`
even after what is inherited changes (`pinned_lines`).

##### `with_descendants`

```python
def with_descendants(pks)
```

The primary key of each role in `pks` that exists, and of every role below them, at any depth.

### `class custom_auth.models.RolePermission`

```python
class RolePermission
```

**Bases:** `PermissionLine`

Satu baris kebijakan milik sebuah role.

Yang tidak ikut turun dari `PermissionLine` cuma field yang memang bukan
milik kebijakan: `expires_at` pada sebuah kebijakan tidak punya arti yang
bisa dijelaskan, dan `granted_by` pada kebijakan menyesatkan karena yang
menyimpannya bukan yang memberikannya kepada seseorang.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `audit_prefetch` | - | - |
| `role` | - | - |

### `class custom_auth.models.Salutation`

```python
class Salutation
```

**Bases:** `models.TextChoices`

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `MR` | - | - |
| `MS` | - | - |

### `class custom_auth.models.UsernameWord`

```python
class UsernameWord
```

**Bases:** `models.Model`

A word of usernames that is not a person's name: a post (`kadiv`), a unit (`sc`), an abbreviation (`adm`).

Read only when someone has no full name, to make their username readable (`clean_username`). A username read
wrongly is fixed with a row here, not by editing the account.

#### Attributes

| Atribut | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `before_name` | - | - |
| `word` | - | - |
| `written` | - | - |

#### Methods

| Method | Ringkasan |
| :--- | :--- |
| `save` | - |

##### `save`

```python
def save(*args, **kwargs)
```

### `custom_auth.models.app_choices`

```python
def custom_auth.models.app_choices()
```

Nama app yang bisa disebut sebuah baris izin.

Diturunkan dari jatah role, bukan diketik ulang sebagai daftar kedua: app
yang ditambahkan ke sebuah role ikut bisa diberikan per user tanpa ada yang
perlu ingat menyalinnya ke sini. Yang ikut: `'*'`, baris yang membuka
semuanya, supaya ia bisa disebut baris izin seperti nama lainnya.

Scopes registered by their owning app (`custom_auth.scopes`) join the
list, labelled with the tab name they stand for. Sorting puts each one
right under its module.

These are keys, one row of the Access Control matrix each. A stored row
holds a key as two columns, whose choices are `module_choices` and
`scope_choices`; migrations before 0014 name this function as the choices
of `app`, so it stays importable under this name.

### `custom_auth.models.clean_username`

```python
def custom_auth.models.clean_username(username)
```

A username read as a name: `heru_wibowo` is "Heru Wibowo", `coo_rosa` "Rosa", and `kadiv_legal` "Kadiv Legal",
since it holds no one's name: a leading post is left out only before a word `UsernameWord` does not know.

### `custom_auth.models.current_role_code`

```python
def custom_auth.models.current_role_code(code)
```

The code a role is known by today: a retired code is redirected, and `-` becomes `_`.

### `custom_auth.models.holds_in_module`

```python
def custom_auth.models.holds_in_module(user, key, action=ACTION_VIEW)
```

`user` holds `key` at `action` and the module that owns `key` at View.

A row on a scope alone opens nothing: a page is asked the module first. The one reading of "the key and its
module" for a key named as a string; a route asks the module of its URL, which `scopes.register` does not require
to be the key's.

### `custom_auth.models.lines_for_level`

```python
def custom_auth.models.lines_for_level(level, inherited)
```

(action, effect) rows one layer needs so that, over a layer resolving to
`inherited`, the pair resolves to `level`.

The inverse of `CustomUser._putuskan`, and shared by both layers that sit on
top of another: a variant role over its parent, and a user's grants over
their role. A level equal to the one below writes nothing, so the module
keeps following it.

### `custom_auth.models.module_choices`

```python
def custom_auth.models.module_choices()
```

The modules a permission row can name, and '*': `app_choices()` without its scopes.

### `custom_auth.models.normalize_whatsapp_number`

```python
def custom_auth.models.normalize_whatsapp_number(raw)
```

`0812-3456-7890`, `+62 812...`, atau `812...` jadi `62812...`.

Kosong tetap kosong. ValueError kalau hasilnya bukan nomor HP Indonesia:
nomor yang salah ketik lebih baik ditolak di form daripada diam-diam tidak
pernah menerima notifikasi.

### `custom_auth.models.permission_keys`

```python
def custom_auth.models.permission_keys(app_name)
```

Keys asked for `app_name`, most specific first: 'pinishi.issues' -> itself, its module, then '*'.

A scope nobody wrote a row for follows its module, so opening a module
keeps opening all of its scopes until one is set on its own. A restricted
scope (`custom_auth.scopes`) has no module to fall back to: nobody wrote a
row, nobody gets it, unless the wildcard was written.

A dotted key that no app registered as a scope is treated the same way,
and for a stronger reason: it is most likely a mistyped name, and
following its module would hand it whatever the module opens. Only a row
on the key itself or on '*' answers for it, and the first ask is logged
(`scopes.report_unregistered`).

### `custom_auth.models.pinned_lines`

```python
def custom_auth.models.pinned_lines(level)
```

(action, effect) rows that resolve to `level` whatever the layers below say.

For a scope set on its own on the Access Control page: it has to keep its
level when its module changes later, up or down, which the fewest-rows
answer of `lines_for_level` does not promise.

### `custom_auth.models.ringkasan_akses`

```python
def custom_auth.models.ringkasan_akses(user)
```

Akses `user` ke tiap modul, beserta asal jawabannya.

Satu baris per app yang terbuka, ditambah baris untuk app yang **jatah
role-nya dibatalkan** sebuah `deny`. Yang terakhir itu justru yang paling
perlu terlihat: pencabutan tidak meninggalkan jejak apa pun di layar --
modulnya cuma hilang -- jadi tanpa barisnya sendiri, satu-satunya cara
mengetahui kenapa seseorang kehilangan akses adalah membaca daftar
penyesuaiannya satu per satu.

App yang memang tidak pernah terbuka untuk orang ini tidak disebut sama
sekali.

Sengaja tinggal di sini, bukan di `admin.py`: jawabannya harus datang dari
`can()` yang sama dengan yang dipakai `AppAccessMiddleware`. Ringkasan yang
dihitung dengan cara sendiri akan berpisah dari yang ditegakkan, dan layar
yang menjanjikan akses yang ternyata ditolak lebih menyesatkan daripada
tidak ada layar sama sekali.

`asal` disusun dengan menanyakan ulang jatah role-nya saja, lalu
membandingkannya dengan jawaban akhir. Itu satu-satunya cara menyebut "dari
role" versus "dari penyesuaian" tanpa menyalin logika resolusinya ke sini --
dan salinan logika resolusi persis yang paling berbahaya untuk dibiarkan
berpisah.

`asal` and `label` are screen text; `origin` and `editable` carry the same
answer for code, so nothing has to compare the wording.

### `custom_auth.models.role_module_access`

```python
def custom_auth.models.role_module_access()
```

Jatah modul per role, dibaca dari setelan lingkungan `ROLE_MODULE_ACCESS_OVERRIDES` saja.

Kode tidak menyebut satu role pun: yang tertulis di env adalah jatah penuh
sebuah role, dan itulah default yang dibandingkan dengan baris di database.
Role yang tidak disebut env tidak punya default dan tidak tersentuh.

Perannya dua, dan keduanya sementara: bahan semai `ensure_roles`, dan
bahan penyusun role yang lahir saat `CustomUserManager` diminta menyebut
code-nya. Begitu rolenya ada di database, baris `RolePermission` yang menjawab.

### `custom_auth.models.roles_as_overrides`

```python
def custom_auth.models.roles_as_overrides(roles)
```

`roles` as the text of a `ROLE_MODULE_ACCESS_OVERRIDES` value: the inverse of `role_module_access`.

The caller links each role's parents and prefetches `permissions`, so no hop up a chain is a query.

### `custom_auth.models.scope_choices`

```python
def custom_auth.models.scope_choices()
```

Names of the registered scopes: which module each belongs to is checked by `PermissionLine.clean`.

### `custom_auth.models.split_key`

```python
def custom_auth.models.split_key(key)
```

('pinishi', 'issues') for 'pinishi.issues', ('pinishi', '') for 'pinishi': a key as its two columns.

The one place a key is cut. A permission row stores the two parts in
`PermissionLine.app` and `.scope`; code names a key as one string
(`can('pinishi.issues')`, a `Scope`), and every reader that needs its
module asks here.

### `custom_auth.models.with_legacy_keys`

```python
def custom_auth.models.with_legacy_keys(jatah)
```

An entry of `ROLE_MODULE_ACCESS_OVERRIDES` with the `admin_panel` flag turned into its scope.

`admin_panel: true` was a flag on the role. It is now the scope
`custom_auth.admin_panel`, so an `.env` written for the flag keeps meaning
what it meant. In an entry that has `permissions` the scope is a key there
(a key written out wins); in one that still uses the lists it joins `apps`
and `readonly_apps`, which `Role._legacy_rows` writes as it always did. A
false flag is dropped. The key is read here and nowhere else;
`manage.py check` still reports it (custom_auth.W001) so the setting gets
rewritten, but a deploy carrying it neither fails nor loses the gate.

## `custom_auth.views`

### Ringkasan Modul

| Function | Ringkasan |
| :--- | :--- |
| `user_create` | - |
| `user_delete` | - |
| `user_list` | - |
| `user_two_factor_reset` | Remove a person's authenticator apps and recovery codes; they sign in with the password alone until they register another. |
| `user_update` | - |

| Attribute | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `WHATSAPP_ERROR` | - | - |

### `custom_auth.views.user_create`

```python
def custom_auth.views.user_create(request)
```

### `custom_auth.views.user_delete`

```python
def custom_auth.views.user_delete(request, pk)
```

### `custom_auth.views.user_list`

```python
def custom_auth.views.user_list(request)
```

### `custom_auth.views.user_two_factor_reset`

```python
def custom_auth.views.user_two_factor_reset(request, pk)
```

Remove a person's authenticator apps and recovery codes; they sign in with the password alone until they register another.

### `custom_auth.views.user_update`

```python
def custom_auth.views.user_update(request, pk)
```

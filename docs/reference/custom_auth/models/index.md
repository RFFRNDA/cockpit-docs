# custom_auth.models

Model pengguna, jabatan, role, dan baris izin RBAC (RolePermission dan PermissionGrant) beserta fungsi resolusi akses, normalisasi nomor WhatsApp, dan signal perubahan role.

## Definition

- **Type:** Module
- **Module:** Custom Auth
- **Namespace:** `custom_auth.models`

## Classes

| Class | Description |
| :--- | :--- |
| [CustomUser](classes/CustomUser/index.md) | Model pengguna kustom turunan AbstractUser yang menyimpan relasi roles, atribut organisasi/kontak, serta logika resolusi izin RBAC dan status admin. |
| [CustomUserManager](classes/CustomUserManager/index.md) | Manager that gives a new account the roles it names, and nothing it does not. |
| [PermissionGrant](classes/PermissionGrant/index.md) | Satu baris = satu pemberian atau pencabutan akses untuk satu orang. |
| [PermissionGrantQuerySet](classes/PermissionGrantQuerySet/index.md) | QuerySet kustom untuk PermissionGrant yang menyediakan filter grant aktif (live) serta sinkronisasi ulang flag admin saat penghapusan massal. |
| [PermissionLine](classes/PermissionLine/index.md) | Bentuk satu baris izin: modul apa, aksi apa, dibuka atau ditutup. |
| [Position](classes/Position/index.md) | A post in the company's structure, as its holder is addressed by it: "CEO", "Head of Treasury". |
| [Role](classes/Role/index.md) | Peran yang dipegang seseorang, beserta jatah modulnya. |
| [RolePermission](classes/RolePermission/index.md) | Satu baris kebijakan milik sebuah role. |
| [Salutation](classes/Salutation/index.md) | Pilihan gelar sapaan (TextChoices) pada CustomUser.salutation yang terdiri atas Mr dan Ms. |
| [UsernameWord](classes/UsernameWord/index.md) | A word of usernames that is not a person's name: a post (`kadiv`), a unit (`sc`), an abbreviation (`adm`). |

## Functions

| Function | Description |
| :--- | :--- |
| [app_choices](functions/app_choices.md) | Nama app yang bisa disebut sebuah baris izin. |
| [clean_username](functions/clean_username.md) | A username read as a name: `heru_wibowo` is "Heru Wibowo", `coo_rosa` "Rosa", and `kadiv_legal` "Kadiv Legal", since it holds no one's name: a leading post is left out only before a word `UsernameWord` does not know. |
| [current_role_code](functions/current_role_code.md) | The code a role is known by today: a retired code is redirected, and `-` becomes `_`. |
| [holds_in_module](functions/holds_in_module.md) | `user` holds `key` at `action` and the module that owns `key` at View. |
| [lines_for_level](functions/lines_for_level.md) | (action, effect) rows one layer needs so that, over a layer resolving to`inherited`, the pair resolves to `level`. |
| [module_choices](functions/module_choices.md) | The modules a permission row can name, and '*': `app_choices()` without its scopes. |
| [normalize_whatsapp_number](functions/normalize_whatsapp_number.md) | `0812-3456-7890`, `+62 812...`, atau `812...` jadi `62812...`. |
| [permission_keys](functions/permission_keys.md) | Keys asked for `app_name`, most specific first: 'pinishi.issues' -> itself, its module, then '*'. |
| [pinned_lines](functions/pinned_lines.md) | (action, effect) rows that resolve to `level` whatever the layers below say. |
| [ringkasan_akses](functions/ringkasan_akses.md) | Akses `user` ke tiap modul, beserta asal jawabannya. |
| [role_module_access](functions/role_module_access.md) | Jatah modul per role, dibaca dari setelan lingkungan `ROLE_MODULE_ACCESS_OVERRIDES` saja. |
| [roles_as_overrides](functions/roles_as_overrides.md) | `roles` as the text of a `ROLE_MODULE_ACCESS_OVERRIDES` value: the inverse of `role_module_access`. |
| [scope_choices](functions/scope_choices.md) | Names of the registered scopes: which module each belongs to is checked by `PermissionLine.clean`. |
| [split_key](functions/split_key.md) | ('pinishi', 'issues') for 'pinishi.issues', ('pinishi', '') for 'pinishi': a key as its two columns. |
| [with_legacy_keys](functions/with_legacy_keys.md) | An entry of `ROLE_MODULE_ACCESS_OVERRIDES` with the `admin_panel` flag turned into its scope. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ACCESS_CHUNK](attributes/ACCESS_CHUNK.md) | Ukuran batch (50 pengguna) yang dibaca sekaligus oleh CustomUserManager.holders_any saat melakukan preload_access. |
| [ACTION_ADD](attributes/ACTION_ADD.md) | Konstanta string 'add' yang merepresentasikan aksi penambahan data pada baris izin RBAC. |
| [ACTION_CHANGE](attributes/ACTION_CHANGE.md) | Konstanta string 'change' yang merepresentasikan aksi pengubahan data pada baris izin RBAC. |
| [ACTION_CHOICES](attributes/ACTION_CHOICES.md) | Daftar tuple pilihan aksi RBAC (view, add, change, delete, edit) untuk field PermissionLine.action. |
| [ACTION_DELETE](attributes/ACTION_DELETE.md) | Konstanta string 'delete' yang merepresentasikan aksi penghapusan data pada baris izin RBAC. |
| [ACTION_EDIT](attributes/ACTION_EDIT.md) | Konstanta string 'edit' yang merepresentasikan seluruh aksi tulis pada baris izin RBAC. |
| [ACTION_RANK](attributes/ACTION_RANK.md) | Pemetaan peringkat numerik aksi RBAC untuk evaluasi allow, di mana edit setara dengan delete pada peringkat 4. |
| [ACTION_VIEW](attributes/ACTION_VIEW.md) | Konstanta string 'view' yang merepresentasikan aksi baca pada baris izin RBAC. |
| [DENY_RANK](attributes/DENY_RANK.md) | Pemetaan peringkat numerik aksi RBAC untuk evaluasi deny, di mana deny edit menutup mulai dari tingkat add ke atas. |
| [EFFECT_ALLOW](attributes/EFFECT_ALLOW.md) | Konstanta string 'allow' untuk baris izin RBAC yang membuka akses. |
| [EFFECT_CHOICES](attributes/EFFECT_CHOICES.md) | Daftar tuple pilihan efek baris izin (allow dan deny) untuk field PermissionLine.effect. |
| [EFFECT_DENY](attributes/EFFECT_DENY.md) | Konstanta string 'deny' untuk baris izin RBAC yang menutup akses. |
| [FOLDS_AS_SCOPES](attributes/FOLDS_AS_SCOPES.md) | Tuple kode role lama (ap_bod) yang saat digabung oleh Role.follow_rename hanya memindahkan scope tanpa membawa level modul. |
| [JATAH_ALLOW_KEYS](attributes/JATAH_ALLOW_KEYS.md) | Pemetaan kunci daftar legacy allow pada ROLE_MODULE_ACCESS_OVERRIDES (readonly_apps, add_apps, change_apps) ke aksi RBAC terkait. |
| [JATAH_DENY_KEYS](attributes/JATAH_DENY_KEYS.md) | Pemetaan kunci daftar legacy deny pada ROLE_MODULE_ACCESS_OVERRIDES ke aksi penolakan RBAC yang bersesuaian. |
| [LEVEL_CHOICES](attributes/LEVEL_CHOICES.md) | Daftar tuple pilihan tingkat akses efektif pada matriks RBAC dari none hingga edit (Delete). |
| [LEVEL_NONE](attributes/LEVEL_NONE.md) | Konstanta string 'none' yang menandakan tidak adanya akses pada evaluasi level modul. |
| [LEVEL_RANK](attributes/LEVEL_RANK.md) | Pemetaan peringkat numerik setiap nilai LEVEL_CHOICES (0 untuk none hingga 4 untuk edit) guna perbandingan tingkat akses. |
| [MODULES](attributes/MODULES.md) | Tuple daftar nama modul aplikasi yang ditawarkan pada antarmuka Access Control dan dijaga AppAccessMiddleware. |
| [NARROWING_DENY](attributes/NARROWING_DENY.md) | Pemetaan level target ke aksi deny yang digunakan untuk menyempitkan level warisan agar berhenti pada level tersebut. |
| [RENAMED_ROLES](attributes/RENAMED_ROLES.md) | Pemetaan kode role lama ke tuple (kode_baru, label_lama) yang dipakai current_role_code dan Role.follow_rename. |
| [RINGKAS_LEVEL](attributes/RINGKAS_LEVEL.md) | Pemetaan konstanta level akses ke teks ringkas tampilan layar yang dipakai oleh ringkasan_akses. |
| [role_duplicated](attributes/role_duplicated.md) | Django Signal yang dikirim oleh Role.duplicate_from dengan argumen source dan target agar aplikasi lain menyalin data terkait role tersebut. |
| [role_merged](attributes/role_merged.md) | Django Signal yang dikirim oleh Role.merge_into sebelum menghapus source agar data milik aplikasi lain dipindahkan ke target. |
| [WHATSAPP_NUMBER](attributes/WHATSAPP_NUMBER.md) | Pola regex terkompilasi untuk memvalidasi nomor WhatsApp Indonesia dalam format internasional tanpa '+' (62...). |
| [WILDCARD](attributes/WILDCARD.md) | Konstanta string '*' yang merepresentasikan kunci akses wildcard untuk seluruh modul dan scope. |

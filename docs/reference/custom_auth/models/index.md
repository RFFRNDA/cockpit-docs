# custom_auth.models

## Definition

- **Type:** Module
- **Module:** Custom Auth
- **Namespace:** `custom_auth.models`

## Classes

| Class | Description |
| :--- | :--- |
| [CustomUser](classes/CustomUser/index.md) | - |
| [CustomUserManager](classes/CustomUserManager/index.md) | Manager that gives a new account the roles it names, and nothing it does not. |
| [PermissionGrant](classes/PermissionGrant/index.md) | Satu baris = satu pemberian atau pencabutan akses untuk satu orang. |
| [PermissionGrantQuerySet](classes/PermissionGrantQuerySet/index.md) | - |
| [PermissionLine](classes/PermissionLine/index.md) | Bentuk satu baris izin: modul apa, aksi apa, dibuka atau ditutup. |
| [Position](classes/Position/index.md) | A post in the company's structure, as its holder is addressed by it: "CEO", "Head of Treasury". |
| [Role](classes/Role/index.md) | Peran yang dipegang seseorang, beserta jatah modulnya. |
| [RolePermission](classes/RolePermission/index.md) | Satu baris kebijakan milik sebuah role. |
| [Salutation](classes/Salutation/index.md) | - |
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
| [ACCESS_CHUNK](attributes/ACCESS_CHUNK.md) | - |
| [ACTION_ADD](attributes/ACTION_ADD.md) | - |
| [ACTION_CHANGE](attributes/ACTION_CHANGE.md) | - |
| [ACTION_CHOICES](attributes/ACTION_CHOICES.md) | - |
| [ACTION_DELETE](attributes/ACTION_DELETE.md) | - |
| [ACTION_EDIT](attributes/ACTION_EDIT.md) | - |
| [ACTION_RANK](attributes/ACTION_RANK.md) | - |
| [ACTION_VIEW](attributes/ACTION_VIEW.md) | - |
| [DENY_RANK](attributes/DENY_RANK.md) | - |
| [EFFECT_ALLOW](attributes/EFFECT_ALLOW.md) | - |
| [EFFECT_CHOICES](attributes/EFFECT_CHOICES.md) | - |
| [EFFECT_DENY](attributes/EFFECT_DENY.md) | - |
| [FOLDS_AS_SCOPES](attributes/FOLDS_AS_SCOPES.md) | - |
| [JATAH_ALLOW_KEYS](attributes/JATAH_ALLOW_KEYS.md) | - |
| [JATAH_DENY_KEYS](attributes/JATAH_DENY_KEYS.md) | - |
| [LEVEL_CHOICES](attributes/LEVEL_CHOICES.md) | - |
| [LEVEL_NONE](attributes/LEVEL_NONE.md) | - |
| [LEVEL_RANK](attributes/LEVEL_RANK.md) | - |
| [MODULES](attributes/MODULES.md) | - |
| [NARROWING_DENY](attributes/NARROWING_DENY.md) | - |
| [RENAMED_ROLES](attributes/RENAMED_ROLES.md) | - |
| [RINGKAS_LEVEL](attributes/RINGKAS_LEVEL.md) | - |
| [role_duplicated](attributes/role_duplicated.md) | - |
| [role_merged](attributes/role_merged.md) | - |
| [WHATSAPP_NUMBER](attributes/WHATSAPP_NUMBER.md) | - |
| [WILDCARD](attributes/WILDCARD.md) | - |

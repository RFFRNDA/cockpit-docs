# Functions (custom_auth.models)

| Function | Description |
| :--- | :--- |
| [app_choices](app_choices.md) | Nama app yang bisa disebut sebuah baris izin. |
| [clean_username](clean_username.md) | A username read as a name: `heru_wibowo` is "Heru Wibowo", `coo_rosa` "Rosa", and `kadiv_legal` "Kadiv Legal", since it holds no one's name: a leading post is left out only before a word `UsernameWord` does not know. |
| [current_role_code](current_role_code.md) | The code a role is known by today: a retired code is redirected, and `-` becomes `_`. |
| [holds_in_module](holds_in_module.md) | `user` holds `key` at `action` and the module that owns `key` at View. |
| [lines_for_level](lines_for_level.md) | (action, effect) rows one layer needs so that, over a layer resolving to`inherited`, the pair resolves to `level`. |
| [module_choices](module_choices.md) | The modules a permission row can name, and '*': `app_choices()` without its scopes. |
| [normalize_whatsapp_number](normalize_whatsapp_number.md) | `0812-3456-7890`, `+62 812...`, atau `812...` jadi `62812...`. |
| [permission_keys](permission_keys.md) | Keys asked for `app_name`, most specific first: 'pinishi.issues' -> itself, its module, then '*'. |
| [pinned_lines](pinned_lines.md) | (action, effect) rows that resolve to `level` whatever the layers below say. |
| [ringkasan_akses](ringkasan_akses.md) | Akses `user` ke tiap modul, beserta asal jawabannya. |
| [role_module_access](role_module_access.md) | Jatah modul per role, dibaca dari setelan lingkungan `ROLE_MODULE_ACCESS_OVERRIDES` saja. |
| [roles_as_overrides](roles_as_overrides.md) | `roles` as the text of a `ROLE_MODULE_ACCESS_OVERRIDES` value: the inverse of `role_module_access`. |
| [scope_choices](scope_choices.md) | Names of the registered scopes: which module each belongs to is checked by `PermissionLine.clean`. |
| [split_key](split_key.md) | ('pinishi', 'issues') for 'pinishi.issues', ('pinishi', '') for 'pinishi': a key as its two columns. |
| [with_legacy_keys](with_legacy_keys.md) | An entry of `ROLE_MODULE_ACCESS_OVERRIDES` with the `admin_panel` flag turned into its scope. |

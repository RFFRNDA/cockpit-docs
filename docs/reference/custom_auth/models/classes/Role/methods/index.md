# Methods (Role)

| Method | Description |
| :--- | :--- |
| [apply_entry](apply_entry.md) | Write this role's rows from an entry in either shape and re-derive its holders' admin columns. |
| [below_sql](below_sql.md) | Subquery of the ids `seeds` (a SELECT of role ids) names and of every role under them, at any depth. |
| [by_code](by_code.md) | The role with this `code`, born from the env entry, or from `entries[code]`, when its row is not there yet. |
| [cache_lines](cache_lines.md) | Keep `lines` (this role's rows) as the map `decide_key` reads, and return it: the one writer of `_line_cache`. |
| [clean](clean.md) | A role cannot inherit from itself, or from a role below it. |
| [copy_levels_from](copy_levels_from.md) | Give this role the levels `source` resolves to, module by module. |
| [dari_jatah](dari_jatah.md) | Buat role beserta baris izinnya dari satu entri jatah modul. |
| [decide](decide.md) | True, False, or None when neither this role nor its parent says anything. |
| [decide_key](decide_key.md) | True, False, or None for exactly `key`: this role first, then its parent. |
| [delete](delete.md) | Refuse before touching anything when someone holds this role. |
| [duplicate_from](duplicate_from.md) | Make this new role a copy of `source`: its levels, and what other apps keep on a role (`role_duplicated`). |
| [follow](follow.md) | Drop this role's own rows for `app_name`, so it resolves from its parent or module. |
| [follow_rename](follow_rename.md) | Move the role `old_code` to the code `RENAMED_ROLES` gives it, or fold it into the role that has it. |
| [follows](follows.md) | No row in this role or its parent names `app_name`: a scope resolves from its module. |
| [induk_dari_jatah](induk_dari_jatah.md) | Role induk yang disebut kunci `parent` sebuah jatah, atau None. |
| [ke_jatah](ke_jatah.md) | This role as an entry of `ROLE_MODULE_ACCESS_OVERRIDES`: inverse of `dari_jatah`. |
| [level_for](level_for.md) | What this role, parent included, opens in `app_name`: a LEVEL_CHOICES value. |
| [lines_for](lines_for.md) | Baris izin role ini untuk satu app. |
| [merge_into](merge_into.md) | Give `target` this role's holders and the levels it opens that `target` does not, then delete this role. |
| [on_cycle](on_cycle.md) | Codes, sorted, of the roles that reach themselves through `parent`. |
| [rantai](rantai.md) | This role, then its parent, then that one's parent, and so on: most specific first. |
| [resync_holders](resync_holders.md) | Re-derive `is_staff`/`is_superuser` of everyone this role's rows reach. |
| [rewriting](rewriting.md) | Rewrite several cells of this role and re-derive its holders' columns once, at the end. |
| [save](save.md) | Menjalankan validasi anti-siklus clean() bila parent berubah sebelum menyimpan instance Role ke database. |
| [set_level](set_level.md) | Rewrite this role's rows for `app_name` as the fewest that resolve to `level`. |
| [with_descendants](with_descendants.md) | The primary key of each role in `pks` that exists, and of every role below them, at any depth. |

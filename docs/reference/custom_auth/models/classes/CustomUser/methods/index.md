# Methods (CustomUser)

| Method | Description |
| :--- | :--- |
| [can](can.md) | Boleh melakukan `action` di app ini? |
| [forget_access](forget_access.md) | Drop what was read about this person's access, so the next question reads it again. |
| [get_additional_data](get_additional_data.md) | What `auditlog` keeps on each row of this person: the roles held when the row was written. The delete row reads it before the delete removes them (`audit.batch`), so it says what the person held when they went. |
| [has_app_access](has_app_access.md) | Boleh membuka app ini. |
| [has_perm](has_perm.md) | Django's `app.verb_model` permission; for the wildcard holder it is answered by `can()`. |
| [has_write_access](has_write_access.md) | Boleh mengubah data di app ini, bukan cuma membacanya. |
| [held_role_chain](held_role_chain.md) | Subquery of the ids of the roles this person holds and every role above them, at any depth. |
| [is_given](is_given.md) | A row on exactly `key` allows `action`: the module and the wildcard do not count. |
| [level_for](level_for.md) | Effective level in `app_name`, grants included: a LEVEL_CHOICES value. |
| [refresh_admin_flags](refresh_admin_flags.md) | Write `is_staff` and `is_superuser` to what `can()` says. |
| [role_level_for](role_level_for.md) | The level this user's role alone gives, before any grant. |
| [set_override](set_override.md) | Replace this user's active grants for `app_name` with the fewest that resolve to `level` on top of their role. |

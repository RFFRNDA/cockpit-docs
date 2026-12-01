# refresh_admin_flags

Write `is_staff` and `is_superuser` to what `can()` says.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def refresh_admin_flags()
```

## Remarks

Django reads both columns in places this code does not reach, so they
stay; this is their only writer. `is_staff` is the admin panel scope,`is_superuser` the wildcard. Called wherever the answer can change:
roles of a person, rows of a role, grants of a person. A grant that
runs out by the clock changes nothing that is written, so the columns
lag it until the next write; `can()`, `has_perm()` and the admin
login gate are asked live and do not.

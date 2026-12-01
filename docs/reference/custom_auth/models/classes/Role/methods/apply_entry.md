# apply_entry

Write this role's rows from an entry in either shape and re-derive its holders' admin columns.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def apply_entry(jatah)
```

## Remarks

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

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `jatah` | - | - |

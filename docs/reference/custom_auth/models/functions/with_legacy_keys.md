# with_legacy_keys

An entry of `ROLE_MODULE_ACCESS_OVERRIDES` with the `admin_panel` flag turned into its scope.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def with_legacy_keys(jatah)
```

## Remarks

`admin_panel: true` was a flag on the role. It is now the scope`custom_auth.admin_panel`, so an `.env` written for the flag keeps meaning
what it meant. In an entry that has `permissions` the scope is a key there
(a key written out wins); in one that still uses the lists it joins `apps`
and `readonly_apps`, which `Role._legacy_rows` writes as it always did. A
false flag is dropped. The key is read here and nowhere else;`manage.py check` still reports it (custom_auth.W001) so the setting gets
rewritten, but a deploy carrying it neither fails nor loses the gate.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `jatah` | - | - |

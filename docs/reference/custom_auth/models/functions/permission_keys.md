# permission_keys

Keys asked for `app_name`, most specific first: 'pinishi.issues' -> itself, its module, then '*'.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def permission_keys(app_name)
```

## Remarks

A scope nobody wrote a row for follows its module, so opening a module
keeps opening all of its scopes until one is set on its own. A restricted
scope (`custom_auth.scopes`) has no module to fall back to: nobody wrote a
row, nobody gets it, unless the wildcard was written.

A dotted key that no app registered as a scope is treated the same way,
and for a stronger reason: it is most likely a mistyped name, and
following its module would hand it whatever the module opens. Only a row
on the key itself or on '*' answers for it, and the first ask is logged
(`scopes.report_unregistered`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |

# is_given

A row on exactly `key` allows `action`: the module and the wildcard do not count.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def is_given(key, action=ACTION_VIEW)
```

## Remarks

The first step of `can()` and nothing more, so for a restricted scope
it says "this person was given it", where `can()` also says yes to
whoever holds `*`. Used by `CustomUserManager.holders(wildcard=False)`.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `key` | - | - |
| `action` | - | `ACTION_VIEW` |

# holders_any

Active people who can do `action` at at least one of `keys` through its URLs.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUserManager`

```python
def holders_any(keys, action=ACTION_VIEW, wildcard=True)
```

## Remarks

`holders` for several keys at once: who is told about an event that
any of a few capabilities act on, and who a demo may offer to be. A
person counts for a key under the same two questions as in `holders`:
the module opens, and the key passes (and, with `wildcard=False`, is
held by a row that names it).

Only people with a row on a key `can()` would look at for `key` are
asked. That is the whole list of candidates, not a shortcut: an allow
can only come from a row on the key itself, its module (unless the
scope is restricted) or the wildcard, so everyone else answers False
without being asked. The module is a second condition on those
candidates, not a way into the list: a module that thousands of
accounts hold (an investors' module) would otherwise make every one of
them a candidate for a scope only a few were given. Asking all active
accounts costs one query each, and this runs on every notification sent
to a desk.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `keys` | - | - |
| `action` | - | `ACTION_VIEW` |
| `wildcard` | - | `True` |

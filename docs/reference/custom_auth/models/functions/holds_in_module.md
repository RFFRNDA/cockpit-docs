# holds_in_module

`user` holds `key` at `action` and the module that owns `key` at View.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def holds_in_module(user, key, action=ACTION_VIEW)
```

## Remarks

A row on a scope alone opens nothing: a page is asked the module first. The one reading of "the key and its
module" for a key named as a string; a route asks the module of its URL, which `scopes.register` does not require
to be the key's.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `user` | - | - |
| `key` | - | - |
| `action` | - | `ACTION_VIEW` |

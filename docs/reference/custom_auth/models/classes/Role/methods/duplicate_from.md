# duplicate_from

Make this new role a copy of `source`: its levels, and what other apps keep on a role (`role_duplicated`).

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def duplicate_from(source)
```

## Remarks

Only Duplicate does this. Copying levels over an existing role (`copy_levels_from` alone) leaves what other
apps keep on it as it is.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `source` | - | - |

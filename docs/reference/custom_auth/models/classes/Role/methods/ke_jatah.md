# ke_jatah

This role as an entry of `ROLE_MODULE_ACCESS_OVERRIDES`: inverse of `dari_jatah`.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def ke_jatah()
```

## Remarks

`permissions` names each key the role has rows for, at the level it ends with once the parent is
counted. A key that only follows its parent or module is left out, as it was written.

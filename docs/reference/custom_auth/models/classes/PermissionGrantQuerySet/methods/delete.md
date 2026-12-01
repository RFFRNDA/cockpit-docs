# delete

Delete, then re-derive the admin columns of everyone who lost a row.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `PermissionGrantQuerySet`

```python
def delete()
```

## Remarks

A queryset delete never calls `PermissionGrant.delete`, which is where
that happens for one row. The admin's "delete selected" is one.

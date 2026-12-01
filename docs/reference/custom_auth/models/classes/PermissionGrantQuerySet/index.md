# PermissionGrantQuerySet

## Definition

- **Type:** Class
- **Namespace:** `custom_auth.models`
- **Bases:** `models.QuerySet`

```python
class PermissionGrantQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [delete](methods/delete.md) | Delete, then re-derive the admin columns of everyone who lost a row. |
| [live](methods/live.md) | The grants not yet expired: the ones `can()` reads. Expired ones stay as the record of what was given. |

# set_override

Replace this user's active grants for `app_name` with the fewest that resolve to `level` on top of their role.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def set_override(app_name, level, granted_by, reason='', expires_at=None)
```

## Remarks

Active grants are deleted rather than stacked: a live deny outranks any
allow added after it, so stacking would leave the new level unreached.
Expired grants stay, as the record of what was once given.

What they sit on is read after the delete, not from the role alone: a
scope override sits on the user's own module grant when there is one.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |
| `level` | - | - |
| `granted_by` | - | - |
| `reason` | - | `''` |
| `expires_at` | - | `None` |

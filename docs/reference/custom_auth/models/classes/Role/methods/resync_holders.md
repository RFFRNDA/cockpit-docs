# resync_holders

Re-derive `is_staff`/`is_superuser` of everyone this role's rows reach.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def resync_holders()
```

## Remarks

Its own holders, and the holders of every role below it, which read
these rows through `parent`. The columns are Django's to read; see`CustomUser.refresh_admin_flags`.

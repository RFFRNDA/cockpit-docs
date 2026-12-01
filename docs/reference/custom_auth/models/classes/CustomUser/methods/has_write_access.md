# has_write_access

Boleh mengubah data di app ini, bukan cuma membacanya.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def has_write_access(app_name)
```

## Remarks

Every write, delete included. A role holding only add or change fails
this on purpose: the callers are view-level gates that do not say
which write they guard, so the narrower level must not pass them.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |

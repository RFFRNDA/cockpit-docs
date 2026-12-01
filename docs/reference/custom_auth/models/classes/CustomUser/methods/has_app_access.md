# has_app_access

Boleh membuka app ini.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `CustomUser`

```python
def has_app_access(app_name)
```

## Remarks

Pembungkus tipis `can(app, 'view')`, dan sengaja dipertahankan: yang
memanggilnya `AppAccessMiddleware`, filter template, `landing_nav`, dan`ship_monitor/media.py`. Semuanya ikut menghitung grant tanpa satu pun
call site perlu disisir.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |

# lines_for

Baris izin role ini untuk satu app.

## Definition

- **Type:** Method
- **Namespace:** `custom_auth.models`
- **Class:** `Role`

```python
def lines_for(app_name)
```

## Remarks

Seluruh barisnya diambil sekali lalu disimpan di instance-nya. Halaman
landing menanyakan aksesnya sekali untuk tiap kartu, dua puluh kali
dalam satu render, dan tanpa cache ini tiap kartu jadi satu query
sendiri. Umurnya tidak perlu diatur: instance rolenya menggantung di
instance user, yang dibuat ulang tiap request.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `app_name` | - | - |

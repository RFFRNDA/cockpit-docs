# normalize_whatsapp_number

`0812-3456-7890`, `+62 812...`, atau `812...` jadi `62812...`.

## Definition

- **Type:** Function
- **Namespace:** `custom_auth.models`

```python
def normalize_whatsapp_number(raw)
```

## Remarks

Kosong tetap kosong. ValueError kalau hasilnya bukan nomor HP Indonesia:
nomor yang salah ketik lebih baik ditolak di form daripada diam-diam tidak
pernah menerima notifikasi.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `raw` | - | - |

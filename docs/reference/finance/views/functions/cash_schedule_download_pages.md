# cash_schedule_download_pages

Daftar potongan berkas untuk menu tombol Download All.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def cash_schedule_download_pages(request)
```

## Remarks

Dihitung di sini dan bukan ikut dirender bersama halamannya: ``COUNT(*)``
atas seluruh tabel tidak dibatasi window seperti query lain di cash
schedule, dan halaman yang dibuka cuma untuk melihat chart tidak perlu
membayarnya. Yang membayar hanya yang benar-benar membuka menunya.

``pages`` kosong berarti seluruhnya muat dalam satu berkas — menunya
menawarkan satu tautan polos, bukan daftar berisi satu baris.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

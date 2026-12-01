# bahan_banding_start

Nyalakan satu run bahan banding, lalu jawab tanpa menunggunya selesai.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def bahan_banding_start(request)
```

## Remarks

Haknya diperiksa lagi di sini walau tombolnya memang cuma dirender untuk
admin: POST-nya bisa dikirim tanpa lewat halaman ini. Begitu juga rentang
tanggalnya, yang di layar sudah dibatasi `type="date"` — pembatas itu ada di
browser, bukan di server.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

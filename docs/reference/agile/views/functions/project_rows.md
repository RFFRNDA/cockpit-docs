# project_rows

Tabel daftar project saja, diambil halamannya lewat htmx.

## Definition

- **Type:** Function
- **Namespace:** `agile.views`

```python
def project_rows(request)
```

## Remarks

Dipanggil saat sebuah nomor halaman diklik. Yang dikirim balik cuma region
tabelnya -- kepala kolom, baris, dan kaki bernomor -- bukan halaman penuh,
jadi panel filter dan angka ringkasan di kepala tabel tidak ikut tertukar di
browser.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

# center_rows

Tabel daftar center saja, diambil halamannya lewat htmx.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_rows(request)
```

## Remarks

Dipanggil saat sebuah nomor halaman diklik. Yang dikirim balik cuma region
tabelnya -- kepala kolom, baris, dan kaki bernomor -- bukan halaman penuh.

Panel filter dan angka ringkasan di kepala tabel tidak ikut terkirim dan
karena itu tidak ikut tertukar di browser.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

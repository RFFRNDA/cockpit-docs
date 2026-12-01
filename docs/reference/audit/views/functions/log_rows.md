# log_rows

Region tabelnya saja, diambil halamannya lewat htmx saat nomor halaman diklik.

## Definition

- **Type:** Function
- **Namespace:** `audit.views`

```python
def log_rows(request)
```

## Remarks

Yang dikirim balik cuma kepala kolom, baris, dan kaki bernomornya. Panel
filter dan angka ringkasan di kepala tabel tidak ikut, jadi keduanya tidak
ikut tertukar di browser.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

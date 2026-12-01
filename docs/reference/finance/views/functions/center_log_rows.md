# center_log_rows

Satu tabel log saja, diambil halamannya lewat htmx.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def center_log_rows(request, pk, side)
```

## Remarks

Dipanggil saat sebuah nomor halaman diklik. Yang dikirim balik cuma region
tabel itu -- kepala kolom, baris, dan kaki bernomor -- bukan halaman penuh,
jadi satu klik di kaki tabel yang satu tidak ikut menghitung ulang enam
agregat kartu di atasnya maupun memindahkan tabel yang satunya.

Angka ringkasan di kartu tidak ikut terkirim dan karena itu tidak ikut
tertukar di browser (03 §6).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
| `side` | - | - |

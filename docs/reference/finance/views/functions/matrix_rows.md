# matrix_rows

Potongan <tr> matriks, diambil halaman lewat htmx.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def matrix_rows(request)
```

## Remarks

Yang dikirim balik cuma baris. Footer, kepala kolom, dan subtotal grup tidak
ikut dihitung ulang di sini dan tidak ikut tertukar di browser, jadi angka
ringkasan di halaman tidak pernah bergerak mengikuti berapa banyak baris
yang sudah dimuat.

Filternya dibaca ulang dari query string yang sama dengan halamannya, dan
kolomnya dibaca dari `cols` -- daftar yang dikirim halaman itu sendiri, jadi
selnya tidak bisa berbeda jumlah dari kepala tabel yang menampungnya.
Karena kolomnya sudah diketahui, agregatnya cukup dipersempit ke cost center
yang benar-benar dirender: biayanya mengikuti besar potongan, bukan besar
tabel kas.
`cols` yang tidak ada -- URL yang diketik tangan, atau halaman yang masih
terbuka dari versi sebelumnya -- tetap dilayani, dengan harga agregat penuh:
kolom kosong baru bisa dibuang setelah semuanya dijumlah.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

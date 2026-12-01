# cash_flow_matrix_card

Isi kartu matriks, diambil halaman lewat htmx sesudah ia terbuka.

## Definition

- **Type:** Function
- **Namespace:** `finance.views`

```python
def cash_flow_matrix_card(request)
```

## Remarks

Panel filter, kepala kolom, kaki tabel, dan angka pembanding di bawahnya --
semua yang menuntut agregat entri kas. Barisnya sendiri masih menyusul lagi
sesudah ini lewat :func:`matrix_rows`; yang dikirim dari sini cuma lipatan
baris beserta kepalanya.

Pemisahannya dari halaman bukan demi menghemat pekerjaan -- pekerjaan yang
sama tetap dikerjakan, cuma di permintaan berikutnya -- melainkan demi punya
tempat untuk mengatakan "sedang dimuat". Selama selusin agregat itu
dikerjakan sebelum `render`, tidak ada satu byte pun yang sudah sampai ke
browser, jadi tidak ada halaman yang bisa menampung penandanya.

**Dipanggil dua kali dalam satu kunjungan**: sekali saat halamannya terbuka,
dan sekali lagi tiap kali pemilih cakupan di kepalanya dipindahkan -- kontrol
itu menukar kartu ini, bukan memuat ulang halamannya. Cakupan yang sudah
pernah dimuat dipasang lagi dari salinan di browser, jadi berpindah
bolak-balik tidak sampai ke sini lagi.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |

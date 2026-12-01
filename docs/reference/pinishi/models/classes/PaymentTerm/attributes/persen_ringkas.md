# persen_ringkas

Persentase tanpa nol di belakang koma, mis. "15" bukan "15.00".

## Definition

- **Type:** Attribute
- **Namespace:** `pinishi.models`
- **Class:** `PaymentTerm`

## Remarks

Nilainya dibungkus `Decimal` dulu, bukan dipakai apa adanya: sebuah baris
yang baru dibuat masih memegang angka persis seperti yang diketikkan
pemanggilnya, dan bilangan bulat tidak punya `normalize()`. Tanpa
pembungkus ini, apa pun yang memanggil `str()` atas baris yang belum
dibaca ulang dari database melempar, termasuk pencatat log perubahan yang
berjalan di luar halaman.

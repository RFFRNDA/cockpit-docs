# Bank

Bank yang bisa dipilih investor, sebagai baris dan bukan `choices`.

## Definition

- **Type:** Class
- **Namespace:** `shipfund.models`
- **Bases:** `models.Model`

```python
class Bank
```

## Remarks

Daftarnya berubah tanpa ada yang menyentuh repo ini: bank merger, berganti
nama, atau berhenti melayani transfer ritel. Daftar yang tertulis di kode
menuntut deploy untuk tiap perubahan seperti itu, sementara daftar yang
tertulis di tabel cukup satu baris di panel admin.

Isinya diterbitkan `seed_bank`, terpisah dari `seed_shipfund`. Keduanya
sama-sama data contoh, tapi yang di sini tidak ikut dibuang bersama campaign
dan investor contoh: tanpa satu pun baris di kelas ini, dropdown di halaman
penempatan dana dan di kotak Payout Account berdiri kosong.

**Barisnya tidak dihapus, dinonaktifkan.** `Order.bank_setor` menunjuk ke
sini dan ia catatan sejarah -- dari bank mana uang sebuah penempatan datang
tidak berubah karena banknya hari ini sudah tidak melayani siapa pun. Itu
yang dijaga `PROTECT` pada kedua FK ke kelas ini, dan itu juga guna
:attr:`aktif`: yang tidak aktif hilang dari dropdown tanpa hilang dari baris
yang terlanjur menunjuknya.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [aktif](attributes/aktif.md) | Menandai apakah bank masih ditawarkan di dropdown pilihan atau hanya dipertahankan pada catatan historis. |
| [nama](attributes/nama.md) | Nama unik bank yang dapat dipilih investor atau dipakai sebagai bank rekening escrow. |

## Methods

| Method | Description |
| :--- | :--- |
| [pilihan](methods/pilihan.md) | Bank yang boleh dipilih: yang aktif, plus yang sedang terpilih. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

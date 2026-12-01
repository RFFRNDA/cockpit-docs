# PaymentNumberImport

One list of payment numbers sent to the import page: who sent it, when, and what each number became (`rows`).

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentNumberImport
```

## Remarks

Written once, when the list has been read, whether it went in or not; a list with no number in it is not
written, and neither is a file that could not be read. `refused` is the code of the refusal when nothing was
imported (an empty or too long list, or a clash found under the lock), and then every row says `refused`. Both
models are append-only, as `PaymentBatchEvent` is: what happened to the proposals afterwards is theirs to say, and a
row keeps the number of the proposal it went to even when that proposal was discarded.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [at](attributes/at.md) | Timestamp saat impor daftar nomor pembayaran dicatat. |
| [by](attributes/by.md) | Relasi foreign key ke pengguna yang mengirim daftar nomor pembayaran. |
| [FILE](attributes/FILE.md) | Konstanta kode sumber `'file'` untuk impor dari unggahan file `.xlsx`. |
| [objects](attributes/objects.md) | Manager bawaan `PaymentNumberImport` yang menggunakan `PaymentNumberImportQuerySet`. |
| [PASTE](attributes/PASTE.md) | Konstanta kode sumber `'paste'` untuk impor dari teks tempelan. |
| [refused](attributes/refused.md) | Kode penolakan ketika seluruh daftar gagal diimpor, atau string kosong jika daftar diproses. |
| [source](attributes/source.md) | Kode sumber masukan daftar (`PASTE` atau `FILE`). |
| [SOURCE_CHOICES](attributes/SOURCE_CHOICES.md) | Daftar pasangan pilihan `(kode, label)` untuk field `source`. |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | Menyimpan log impor baru dan menolak pembaruan log yang sudah ada agar bersifat append-only. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `PaymentNumberImport` yang mengurutkan riwayat dari yang paling baru (`-at`, `-pk`). |

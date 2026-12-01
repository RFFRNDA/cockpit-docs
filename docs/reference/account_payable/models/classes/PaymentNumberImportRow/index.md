# PaymentNumberImportRow

What one number of an import became: a proposal it went into, a reason it was left out, or why it was refused.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentNumberImportRow
```

## Remarks

`outcome` is `RECORDED` (in the recorded proposal), `DRAFTED` (in the draft), one of `LEFT_OUT` (`SKIPPED`: already
in another proposal; `SAME_INSTALLMENT`: another number of the list pays the same installment; `REPEATED`: the list
holds the number again), `REFUSED` (the whole list was), or the code of the problem that kept it out
(`services.batch_import.MESSAGES`), which with `REFUSED` is what the pages call not added.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [batch](attributes/batch.md) | Relasi opsional ke `PaymentBatch` tempat nomor masuk atau berada (di-set null bila batch dibuang). |
| [batch_number](attributes/batch_number.md) | Salinan ID numerik proposal tujuan yang tetap tersimpan meskipun `batch` terkait sudah dihapus. |
| [DRAFTED](attributes/DRAFTED.md) | Konstanta kode hasil `'drafted'` ketika nomor pembayaran masuk ke proposal draft. |
| [LEFT_OUT](attributes/LEFT_OUT.md) | Tuple kode hasil bagi nomor yang dilewati (`SKIPPED`, `SAME_INSTALLMENT`, `REPEATED`). |
| [NOT_FOUND](attributes/NOT_FOUND.md) | Konstanta kode masalah `'not_found'` ketika belum ada AP yang memegang nomor pembayaran tersebut. |
| [number](attributes/number.md) | Nomor pembayaran pada baris masukan yang dipotong hingga `NUMBER_LENGTH` karakter. |
| [NUMBER_LENGTH](attributes/NUMBER_LENGTH.md) | Batas maksimum karakter kolom `number` yang mengikuti `AskedPaymentNumber.NUMBER_LENGTH`. |
| [outcome](attributes/outcome.md) | Kode hasil penempatan atau kode masalah yang dialami nomor pembayaran ini. |
| [RECORDED](attributes/RECORDED.md) | Konstanta kode hasil `'recorded'` ketika nomor pembayaran masuk ke batch `recorded`. |
| [REFUSED](attributes/REFUSED.md) | Konstanta kode hasil `'refused'` ketika seluruh daftar impor ditolak. |
| [REPEATED](attributes/REPEATED.md) | Konstanta kode hasil `'repeated'` ketika nomor pembayaran muncul lebih dari satu kali dalam satu daftar. |
| [row](attributes/row.md) | Nomor baris asal dalam teks tempelan atau file Excel. |
| [run](attributes/run.md) | Relasi foreign key ke `PaymentNumberImport` induk dari baris log ini. |
| [SAME_INSTALLMENT](attributes/SAME_INSTALLMENT.md) | Konstanta kode hasil `'same_installment'` ketika nomor lain dalam daftar yang sama sudah mencakup installment yang sama. |
| [SKIPPED](attributes/SKIPPED.md) | Konstanta kode hasil `'skipped'` ketika installment pembayaran sudah berada di proposal lain. |
| [WENT](attributes/WENT.md) | Tuple seluruh kode hasil yang tergolong masuk atau tercakup proposal (`RECORDED`, `DRAFTED`, dan `LEFT_OUT`). |

## Methods

| Method | Description |
| :--- | :--- |
| [added_by_imports_of_kind](methods/added_by_imports_of_kind.md) | The rows that went into a proposal (recorded or drafted) in imports of the kind `by` works in: the one rule of a number "added later", for the history's counts and for the page of an import. |
| [save](methods/save.md) | Menyimpan baris hasil impor baru dan menolak pengubahan baris yang sudah tersimpan agar tetap append-only. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `PaymentNumberImportRow` untuk pengurutan berdasarkan `row` lalu `pk`. |

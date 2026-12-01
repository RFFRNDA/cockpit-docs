# Attributes (PaymentNumberImportRow)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [batch](batch.md) | - | Relasi opsional ke `PaymentBatch` tempat nomor masuk atau berada (di-set null bila batch dibuang). |
| [batch_number](batch_number.md) | - | Salinan ID numerik proposal tujuan yang tetap tersimpan meskipun `batch` terkait sudah dihapus. |
| [DRAFTED](DRAFTED.md) | - | Konstanta kode hasil `'drafted'` ketika nomor pembayaran masuk ke proposal draft. |
| [LEFT_OUT](LEFT_OUT.md) | - | Tuple kode hasil bagi nomor yang dilewati (`SKIPPED`, `SAME_INSTALLMENT`, `REPEATED`). |
| [NOT_FOUND](NOT_FOUND.md) | - | Konstanta kode masalah `'not_found'` ketika belum ada AP yang memegang nomor pembayaran tersebut. |
| [number](number.md) | - | Nomor pembayaran pada baris masukan yang dipotong hingga `NUMBER_LENGTH` karakter. |
| [NUMBER_LENGTH](NUMBER_LENGTH.md) | - | Batas maksimum karakter kolom `number` yang mengikuti `AskedPaymentNumber.NUMBER_LENGTH`. |
| [outcome](outcome.md) | - | Kode hasil penempatan atau kode masalah yang dialami nomor pembayaran ini. |
| [RECORDED](RECORDED.md) | - | Konstanta kode hasil `'recorded'` ketika nomor pembayaran masuk ke batch `recorded`. |
| [REFUSED](REFUSED.md) | - | Konstanta kode hasil `'refused'` ketika seluruh daftar impor ditolak. |
| [REPEATED](REPEATED.md) | - | Konstanta kode hasil `'repeated'` ketika nomor pembayaran muncul lebih dari satu kali dalam satu daftar. |
| [row](row.md) | - | Nomor baris asal dalam teks tempelan atau file Excel. |
| [run](run.md) | - | Relasi foreign key ke `PaymentNumberImport` induk dari baris log ini. |
| [SAME_INSTALLMENT](SAME_INSTALLMENT.md) | - | Konstanta kode hasil `'same_installment'` ketika nomor lain dalam daftar yang sama sudah mencakup installment yang sama. |
| [SKIPPED](SKIPPED.md) | - | Konstanta kode hasil `'skipped'` ketika installment pembayaran sudah berada di proposal lain. |
| [WENT](WENT.md) | - | Tuple seluruh kode hasil yang tergolong masuk atau tercakup proposal (`RECORDED`, `DRAFTED`, dan `LEFT_OUT`). |

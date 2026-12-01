# Attributes (PaymentNumberImport)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [at](at.md) | - | Timestamp saat impor daftar nomor pembayaran dicatat. |
| [by](by.md) | - | Relasi foreign key ke pengguna yang mengirim daftar nomor pembayaran. |
| [FILE](FILE.md) | - | Konstanta kode sumber `'file'` untuk impor dari unggahan file `.xlsx`. |
| [objects](objects.md) | - | Manager bawaan `PaymentNumberImport` yang menggunakan `PaymentNumberImportQuerySet`. |
| [PASTE](PASTE.md) | - | Konstanta kode sumber `'paste'` untuk impor dari teks tempelan. |
| [refused](refused.md) | - | Kode penolakan ketika seluruh daftar gagal diimpor, atau string kosong jika daftar diproses. |
| [source](source.md) | - | Kode sumber masukan daftar (`PASTE` atau `FILE`). |
| [SOURCE_CHOICES](SOURCE_CHOICES.md) | - | Daftar pasangan pilihan `(kode, label)` untuk field `source`. |

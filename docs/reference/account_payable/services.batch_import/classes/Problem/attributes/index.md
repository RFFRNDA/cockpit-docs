# Attributes (Problem)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [code](code.md) | `str` | Kode string alasan gagalnya penambahan nomor pembayaran atau keseluruhan daftar. |
| [entry](entry.md) | `int \| None` | ID `APEntry` pemilik pembayaran terkait apabila nomor ditemukan pada sebuah AP. |
| [number](number.md) | `str` | Nomor pembayaran yang mengalami kendala (kosong untuk error keseluruhan daftar). |
| [reason](reason.md) | `str` | Kode alasan penahanan `HeldErpPayment.reason` apabila `code` bernilai `'held'`. |
| [row](row.md) | `int \| None` | Nomor baris 1-based asal masalah, atau None jika kendala berlaku untuk seluruh daftar. |

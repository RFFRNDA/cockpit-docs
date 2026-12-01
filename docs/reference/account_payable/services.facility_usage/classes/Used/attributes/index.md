# Attributes (Used)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | `Decimal \| None` | Total pemakaian limit fasilitas pada hari acuan, atau None jika belum dapat dihitung. |
| [as_of](as_of.md) | `object` | Tanggal `as_of` dari daftar bank terbaru yang dibaca untuk fasilitas ini, atau None bila tidak diketahui. |
| [reason](reason.md) | `str` | Kode alasan ketika `amount` bernilai None (`NO_RULE`, `NO_LISTS`, atau `NO_AMOUNT`), atau string kosong bila terhitung. |
| [uncounted](uncounted.md) | `int` | Banyaknya item `Use` penahan limit yang tidak memiliki nominal sehingga tidak masuk hitungan `amount`. |
| [uncounted_why](uncounted_why.md) | - | Properti yang memformat jumlah `uncounted` menjadi kalimat keterangan dokumen atau baris tanpa nominal. |
| [why](why.md) | - | `reason` as a sentence, and '' for a facility that has an amount. |

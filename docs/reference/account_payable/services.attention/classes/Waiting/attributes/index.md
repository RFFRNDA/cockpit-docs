# Attributes (Waiting)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [action](action.md) | `str` | Teks langkah tindakan yang dianjurkan untuk menyelesaikan baris perhatian ini. |
| [amount](amount.md) | `Decimal \| None` | Nominal pembayaran atau installment terkait dalam mata uang asalnya, atau None jika tidak berlaku. |
| [batch_id](batch_id.md) | `int \| None` | ID `PaymentBatch` terkait untuk baris yang bersumber dari installment dalam proposal disetujui atau tercatat. |
| [currency](currency.md) | `str` | Simbol mata uang untuk `amount`, atau string kosong jika tidak memiliki nominal. |
| [day](day.md) | `date \| None` | Tanggal pembayaran dari dokumen ERP jika tersedia, atau None. |
| [entry_id](entry_id.md) | `int \| None` | ID `APEntry` tujuan tautan halaman AP, atau None jika belum memiliki AP. |
| [href](href.md) | `str` | URL tujuan alternatif ketika baris tidak menautkan ke halaman AP, seperti tautan ke halaman Facility usage. |
| [key](key.md) | `str` | Kunci string unik pengidentifikasi setiap baris di tabel Needs attention. |
| [number](number.md) | `str` | Nomor pembayaran, BTD, dokumen bank, atau label AP yang ditampilkan pada kolom nomor. |
| [obligo_id](obligo_id.md) | `int \| None` | ID `ObligoLine` terkait untuk baris perhatian yang berasal dari daftar Obligo. |
| [since](since.md) | `datetime \| None` | Timestamp mulai item menunggu perhatian berdasarkan waktu penahanan, perubahan ERP, atau pencatatan daftar. |
| [vendor](vendor.md) | `str` | Nama vendor atau partner penerima yang ditampilkan pada baris tabel perhatian. |
| [vendors](vendors.md) | `tuple[Vendor, Vendor] \| None` | Pasangan objek `(Vendor, Vendor)` untuk baris vendor mirip guna menjalankan aksi pengelompokan atau pemisahan. |
| [voucher](voucher.md) | `str` | Teks nomor voucher pembayaran ERP terkait, atau string kosong bila tidak ada. |
| [why](why.md) | `str` | Kalimat alasan mengapa item ini masuk dalam daftar Needs attention. |

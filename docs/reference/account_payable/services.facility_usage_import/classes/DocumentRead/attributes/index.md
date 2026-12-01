# Attributes (DocumentRead)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [amount](amount.md) | `Decimal \| None` | Nominal dokumen yang dibaca dari kolom Nominal pada blok dokumen rekap bank. |
| [beneficiary](beneficiary.md) | `str` | Teks nama penerima manfaat dokumen dari kolom `Nama Beneficiary`. |
| [expires_on](expires_on.md) | `datetime.date \| None` | Tanggal jatuh tempo dokumen dari kolom `Tanggal Jatuh Tempo`. |
| [issued_on](issued_on.md) | `datetime.date \| None` | Tanggal terbit dokumen dari kolom `Tanggal Terbit`. |
| [key](key.md) | - | Properti yang mengembalikan pasangan `(product, document_key(number))` sebagai identitas unik dokumen dalam satu impor. |
| [note](note.md) | `str` | Teks keterangan dokumen dari kolom `Keterangan`. |
| [number](number.md) | `str` | Nomor dokumen SKBDN atau garansi bank dari kolom `No SKBDN / BG`. |
| [product](product.md) | `str` | Nama produk instrumen dalam bentuk kanonik (`PaymentInstrument.canonical`) dari kolom `Produk`. |
| [project_code](project_code.md) | `str` | Teks kode proyek dari kolom `Proyek`. |
| [SAME](SAME.md) | - | Pemetaan atribut `DocumentRead` ke nama kolom header untuk memeriksa konsistensi nilai antarbaris satu dokumen. |
| [stages](stages.md) | `list` | Daftar objek `StageRead` yang terkumpul dari setiap baris tahap UPAS milik dokumen ini. |
| [upas_status](upas_status.md) | `str` | Teks status UPAS dokumen dari kolom `Status UPAS`. |
| [where](where.md) | `tuple` | Tuple `(sheet_title, row)` lokasi baris pertama dokumen ini ditemukan pada file Excel. |

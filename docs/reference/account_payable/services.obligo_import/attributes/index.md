# Attributes (account_payable.services.obligo_import)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [HEADING](HEADING.md) | - | Pola regex batas kata untuk mengenali kata `btd` secara case-insensitive pada baris header tempelan Obligo. |
| [LABELS](LABELS.md) | - | Pemetaan kunci judul kolom sheet Obligo ke peran field internal, `unread`, atau `skip`. |
| [LONGEST](LONGEST.md) | - | Batas maksimum karakter input yang diambil dari panjang terpendek antara `Vendor.name` dan `Btd.number`. |
| [NO_VENDOR](NO_VENDOR.md) | - | Pesan error ketika teks nama penerima pada baris Obligo tidak dapat dibuatkan `Vendor`. |
| [POSITIONAL](POSITIONAL.md) | - | Tuple urutan tiga peran kolom default (`'name'`, `'btd'`, `'due_date'`) untuk teks tempelan tanpa baris header. |
| [SHEET_TITLES](SHEET_TITLES.md) | - | Frozenset judul sub-bagian sheet (`'belum jalan'`, `'pengajuan baru'`) yang dilewati sebagai baris non-data. |

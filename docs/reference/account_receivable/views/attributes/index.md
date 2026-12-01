# Attributes (account_receivable.views)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [AGES](AGES.md) | - | Daftar pasangan `(key, label)` kelompok umur keterlambatan piutang dari `aging_report.BUCKETS`. |
| [aging_table_spec](aging_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel aging piutang per pelanggan berkapasitas 50 baris per halaman. |
| [CHOICES_BY_ID](CHOICES_BY_ID.md) | - | Batas maksimum pilihan (`100_000`) agar filter pelanggan, proyek, dan penanggung jawab tetap memilih berdasarkan ID. |
| [invoice_table_spec](invoice_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel daftar dokumen AR beserta kolom, queryset beranotasi angka dan tahap, serta filternya. |
| [STATUSES](STATUSES.md) | - | Tuple pasangan `(kode, label)` pilihan status piutang (`open`, `overdue`, `due_soon`, `paid`). |
| [TOP_CUSTOMERS](TOP_CUSTOMERS.md) | - | Jumlah pelanggan teratas berdasarkan saldo piutang (`5`) yang ditampilkan di halaman overview AR. |

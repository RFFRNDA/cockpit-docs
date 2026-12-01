# Attributes (fraud_detection.views)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ACCOUNTS_PER_PAGE](ACCOUNTS_PER_PAGE.md) | - | Jumlah baris `ErpAccount` per halaman pada pemilih akun di pengaturan aturan `GL-MAN-007` (`50`). |
| [alert_table_spec](alert_table_spec.md) | - | Deklarasi `TableSpec` untuk tabel antrean alert lengkap dengan cakupan terbuka/semua, kolom, dan filternya. |
| [APP_SLUG](APP_SLUG.md) | - | Slug modul `'fraud_detection'` untuk memeriksa hak akses tulis pengguna pada aplikasi Fraud Detection. |
| [DATE_KEYS](DATE_KEYS.md) | - | Himpunan kunci kolom snapshot yang nilainya berformat tanggal ISO agar diformat sebagai tanggal pada tabel bukti. |
| [FIELDS](FIELDS.md) | - | Kamus pemetaan kunci kolom snapshot bukti ke pasangan `(judul kolom, teks penjelasan hover)`. |
| [HINTS_BY_TITLE](HINTS_BY_TITLE.md) | - | Kamus pemetaan judul kolom tabel bukti ke teks penjelasan hover yang diturunkan dari `FIELDS`. |
| [MANUAL](MANUAL.md) | - | Path berkas PDF panduan pengguna (`manual/user-manual.pdf`) di dalam direktori `fraud_detection`. |
| [MONEY_KEYS](MONEY_KEYS.md) | - | Tuple kunci kolom snapshot (`'amount'`, `'usual_amount'`, `'largest_before'`) yang ditampilkan bersama kode mata uangnya. |
| [QUEUE_ORDER](QUEUE_ORDER.md) | - | Tuple urutan antrean temuan berdasarkan `risk_score` tertinggi (null di akhir), `-detected_at`, dan `-pk`. |
| [SOURCE_KINDS](SOURCE_KINDS.md) | - | Kamus pemetaan nama sumber model AP ke parameter jenis sumber pada rute `account_payable:agent_source`. |
| [SOURCE_LABELS](SOURCE_LABELS.md) | - | Kamus pemetaan nama model atau tabel sumber bukti ke label ramah pembaca pada tabel bukti alert. |
| [VALUE_LABELS](VALUE_LABELS.md) | - | Kamus pemetaan kunci kolom snapshot bukti ke judul kolom tampilannya yang diturunkan dari `FIELDS`. |

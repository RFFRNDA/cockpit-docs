# Attributes (finance.views)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [CASH_FLOW_DEFAULT_TAB](CASH_FLOW_DEFAULT_TAB.md) | - | Kunci tab bawaan halaman Cash Flow (`'timeline'`) dari entri pertama `CASH_FLOW_READINGS`. |
| [CASH_FLOW_READINGS](CASH_FLOW_READINGS.md) | - | Tuple definisi tiga tab pembacaan halaman Cash Flow (`timeline`, `flow`, `pivot`) beserta label dan rutenya. |
| [CENTER_ENTRY_FIELDS](CENTER_ENTRY_FIELDS.md) | - | Kamus pemetaan sisi center (`'cost'`, `'revenue'`) ke nama kolom ForeignKey pada `CashFlowEntry`. |
| [CENTER_LOG_PAGE_SIZE](CENTER_LOG_PAGE_SIZE.md) | - | Jumlah baris per halaman pada tabel log entri kas halaman detail center dan detail proyek (`10`). |
| [CENTER_LOG_SIDES](CENTER_LOG_SIDES.md) | - | Kamus konfigurasi dua tabel log pada halaman detail center (`'used'` dan `'funded'`) beserta kolom dan rutenya. |
| [CENTER_PAGE_PARAM](CENTER_PAGE_PARAM.md) | - | Nama parameter query string (`'cpage'`) untuk paginasi daftar center agar tidak bertabrakan dengan parameter halaman matriks. |
| [CENTER_ROW_PAGE_SIZE](CENTER_ROW_PAGE_SIZE.md) | - | Jumlah baris per halaman pada tabel daftar center (`10`). |
| [CENTER_SEARCH_LIMIT](CENTER_SEARCH_LIMIT.md) | - | Batas jumlah maksimum hasil pencarian center per permintaan pada combobox entri manual (`20`). |
| [CENTER_SLUG](CENTER_SLUG.md) | - | Slug modul (`'finance'`) yang dipakai untuk memeriksa hak akses tulis pengguna. |
| [CENTERED_SCHEDULE_PRESET](CENTERED_SCHEDULE_PRESET.md) | - | Kunci preset rentang tanggal simetris di sekitar hari ini (`'-30:30'`) yang dibentuk dari `DEFAULT_SCHEDULE_SPAN`. |
| [DEFAULT_SCHEDULE_PRESET](DEFAULT_SCHEDULE_PRESET.md) | - | Preset rentang tanggal bawaan (`'all'`) saat permintaan cash schedule tidak menyertakan parameter rentang. |
| [DEFAULT_SCHEDULE_SPAN](DEFAULT_SCHEDULE_SPAN.md) | - | Jumlah hari setengah lebar rentang tanggal bawaan di sekitar hari ini (`30`). |
| [ETL_HISTORY_AXES](ETL_HISTORY_AXES.md) | - | Tuple pasangan `(key, title)` sumbu agregasi yang ditampilkan pada halaman riwayat perubahan `etl_cashflow`. |
| [logger](logger.md) | - | Instance logger modul `finance.views` untuk mencatat error eksekusi perintah dan proses view. |
| [MATRIX_ACTUALITY_CHOICES](MATRIX_ACTUALITY_CHOICES.md) | - | Tuple nilai filter basis aktualitas entri yang diizinkan pada matriks (`'actual'`, `'planned'`, `'all'`). |
| [MATRIX_FILTER_KEYS](MATRIX_FILTER_KEYS.md) | - | Tuple kunci query string form filter tampilan Treasury Pivot matriks. |
| [MATRIX_ROW_PAGE_SIZE](MATRIX_ROW_PAGE_SIZE.md) | - | Jumlah baris cost center per potongan saat memuat baris matriks secara bertahap via htmx (`100`). |
| [MATRIX_SESSION_KEY](MATRIX_SESSION_KEY.md) | - | Kunci session untuk menyimpan query filter terakhir tampilan Treasury Pivot antar kunjungan. |
| [MATRIX_VIEW_FLOW](MATRIX_VIEW_FLOW.md) | - | Konstanta nilai parameter `view` untuk tampilan Project Flow (`'flow'`). |
| [MATRIX_VIEW_KEY](MATRIX_VIEW_KEY.md) | - | Nama parameter query string (`'view'`) untuk memilih mode tampilan matriks. |
| [MATRIX_VIEW_PIVOT](MATRIX_VIEW_PIVOT.md) | - | Konstanta nilai parameter `view` untuk tampilan Treasury Pivot (`'pivot'`). |
| [MATRIX_ZERO](MATRIX_ZERO.md) | - | Konstanta `Decimal('0.00')` untuk nilai awal penjumlahan sel dan total matriks. |
| [MAX_SCHEDULE_POINTS](MAX_SCHEDULE_POINTS.md) | - | Batas maksimum titik (`730`) yang dapat digambar pada grafik cash schedule dalam satu kali render. |
| [PIVOT_ONLY_KEYS](PIVOT_ONLY_KEYS.md) | - | Tuple kunci query string khusus Treasury Pivot untuk mengarahkan tautan lama ke mode pivot. |
| [PROJECT_LOG_SIDES](PROJECT_LOG_SIDES.md) | - | Kamus konfigurasi tiga tabel log arus kas aktual (`'funded'`, `'received'`, `'used'`) pada halaman detail proyek. |
| [RECEIVED_DETAIL_LIMIT](RECEIVED_DETAIL_LIMIT.md) | - | Batas panjang karakter teks voucher per baris pada popover rincian penerimaan proyek (`60`). |
| [SCHEDULE_MEMORY_KEYS](SCHEDULE_MEMORY_KEYS.md) | - | Tuple kunci query string filter Timeline (`'days'`, `'start'`, `'end'`) yang disimpan di session. |
| [SCHEDULE_RANGE_ALL](SCHEDULE_RANGE_ALL.md) | - | Konstanta nilai parameter `days` (`'all'`) yang meminta rentang seluruh entri kas tercatat. |
| [SCHEDULE_ROW_PAGE_SIZE](SCHEDULE_ROW_PAGE_SIZE.md) | - | Jumlah baris per halaman pada keempat tabel kuadran cash schedule (`10`). |
| [SCHEDULE_SESSION_KEY](SCHEDULE_SESSION_KEY.md) | - | Kunci session untuk menyimpan query filter terakhir tab Timeline antar kunjungan. |
| [UNPLACED_PROJECT](UNPLACED_PROJECT.md) | - | Objek `SimpleNamespace` penampung proyek tak dikenal (`pk=None`) untuk halaman entri kas tanpa proyek. |

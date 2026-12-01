# finance.views

View manajemen Cash Flow bertab, daftar dan detail center maupun proyek, master mata uang, ekspor Excel dan PDF, serta sinkronisasi dan impor arus kas.

## Definition

- **Type:** Module
- **Module:** Finance
- **Namespace:** `finance.views`

## Classes

| Class | Description |
| :--- | :--- |
| [CashFlowEntryDeleteView](classes/CashFlowEntryDeleteView/index.md) | Class-based `DeleteView` untuk menghapus `CashFlowEntry` dengan pengalihan kembali ke `next` atau tab Timeline. |
| [CashFlowEntryUpdateView](classes/CashFlowEntryUpdateView/index.md) | Class-based `UpdateView` untuk menyunting `CashFlowEntry` memakai `CashFlowEntryForm` lalu kembali ke tab Timeline. |
| [CurrencyCreateView](classes/CurrencyCreateView/index.md) | Class-based `CreateView` untuk menambahkan `Currency` baru memakai `CurrencyForm` dan kembali ke daftar mata uang. |
| [CurrencyDeleteView](classes/CurrencyDeleteView/index.md) | Class-based `DeleteView` untuk menghapus `Currency` lalu mengalihkan ke `next` atau daftar mata uang. |
| [CurrencyUpdateView](classes/CurrencyUpdateView/index.md) | Class-based `UpdateView` untuk memperbarui `Currency` memakai `CurrencyForm` dan kembali ke daftar mata uang. |
| [FromEntityPage](classes/FromEntityPage/index.md) | An old per-entity page address, sent to the same tab of the one Cash Flow page. |
| [ReturnToTimeline](classes/ReturnToTimeline/index.md) | Save and Cancel both return to the Timeline tab. |
| [ToCenterList](classes/ToCenterList/index.md) | Alamat lama yang menyebut satu baris center, dialihkan ke daftarnya. |
| [UsedAsSide](classes/UsedAsSide/index.md) | Chip "Cost center" / "Revenue center": pernah dipakai di sisi itu. |

## Functions

| Function | Description |
| :--- | :--- |
| [bahan_banding_download](functions/bahan_banding_download.md) | Workbook bahan banding yang sudah jadi, sebagai unduhan. |
| [bahan_banding_start](functions/bahan_banding_start.md) | Nyalakan satu run bahan banding, lalu jawab tanpa menunggunya selesai. |
| [bahan_banding_status](functions/bahan_banding_status.md) | Keadaan run bahan banding sekarang, sebagai JSON. Ditanyakan berulang. |
| [cash_flow](functions/cash_flow.md) | One tab of the Cash Flow page. |
| [cash_flow_matrix_card](functions/cash_flow_matrix_card.md) | Isi kartu matriks, diambil halaman lewat htmx sesudah ia terbuka. |
| [cash_schedule_coverage](functions/cash_schedule_coverage.md) | Berapa entri yang tercatat seluruhnya, terlepas dari window yang dibuka. |
| [cash_schedule_data](functions/cash_schedule_data.md) | JSON slice of the schedule: the entries themselves, plus the balances. |
| [cash_schedule_download_pages](functions/cash_schedule_download_pages.md) | Daftar potongan berkas untuk menu tombol Download All. |
| [cash_schedule_lifetime](functions/cash_schedule_lifetime.md) | Net cash flow over all recorded entries, not the page window. |
| [cash_schedule_rows](functions/cash_schedule_rows.md) | Satu halaman baris untuk satu dari keempat tabel cash schedule. |
| [center_card](functions/center_card.md) | Kartu daftar center utuh, diambil halamannya lewat htmx. |
| [center_create](functions/center_create.md) | View CRUD untuk membuat baris `CenterData` baru lewat `CenterDataForm` dan kembali ke daftar center. |
| [center_delete](functions/center_delete.md) | View CRUD untuk menghapus `CenterData` setelah memvalidasi bahwa center tidak dirujuk `CashFlowEntry` atau `CashFlowEntryOverride`. |
| [center_detail](functions/center_detail.md) | Satu center dilihat dari kedua sisinya sekaligus. |
| [center_list](functions/center_list.md) | Daftar center, satu untuk seluruh aplikasi. |
| [center_log_entries](functions/center_log_entries.md) | Entri kas satu sisi sebuah `CenterData`, sebelum satu filter pun dipakai. |
| [center_log_rows](functions/center_log_rows.md) | Satu tabel log saja, diambil halamannya lewat htmx. |
| [center_log_table_spec](functions/center_log_table_spec.md) | Deklarasi tabel log entri kas untuk satu sisi. |
| [center_rows](functions/center_rows.md) | Tabel daftar center saja, diambil halamannya lewat htmx. |
| [center_search](functions/center_search.md) | Center yang cocok kata kunci, sumber daftar untuk dropdown entri manual. |
| [center_table_spec](functions/center_table_spec.md) | Deklarasi tabel daftar center. |
| [center_update](functions/center_update.md) | View CRUD untuk menyunting `CenterData` yang sudah ada lewat `CenterDataForm` dan kembali ke daftar center. |
| [currency_list](functions/currency_list.md) | View untuk menampilkan daftar `Currency` beserta kurs terbarunya dengan fitur pencarian, filter simbol, dan paginasi. |
| [download_cash_schedule_excel](functions/download_cash_schedule_excel.md) | Baris CashFlowEntry sebagai Excel, seluruhnya atau sebatas yang tersaring. |
| [download_center_log_excel](functions/download_center_log_excel.md) | Entri kas satu center, kedua sisi sekaligus, sebagai Excel. |
| [download_import_template](functions/download_import_template.md) | Serve template Excel hasil `import_cashflow --export-template`. |
| [download_matrix_excel](functions/download_matrix_excel.md) | Matrix yang sedang tampil, sebagai .xlsx. |
| [download_matrix_pdf](functions/download_matrix_pdf.md) | View untuk menyusun dan mengunduh Cost Center Financing Matrix terfilter dalam format PDF lanskap A4 (dalam miliar Rp). |
| [download_project_log_excel](functions/download_project_log_excel.md) | The entries of one project, both sides, as Excel: the project page's two tables in one file. |
| [etl_cashflow_history](functions/etl_cashflow_history.md) | Riwayat perbandingan sebelum/sesudah tiap run `etl_cashflow`. |
| [etl_cashflow_start](functions/etl_cashflow_start.md) | Nyalakan satu run ETL, lalu jawab tanpa menunggunya selesai. |
| [etl_cashflow_status](functions/etl_cashflow_status.md) | View JSON yang mengembalikan status run ETL cash flow terkini via `erp_run.status_view` bagi admin finance. |
| [etl_cron_toggle](functions/etl_cron_toggle.md) | Nyalakan atau matikan sinkronisasi terjadwal. |
| [import_cash_flow](functions/import_cash_flow.md) | View untuk mengunggah file Excel cash flow dengan konversi otomatis, simulasi dry-run, auto-create master data, dan panel sinkronisasi ETL. |
| [matrix_axis_centers](functions/matrix_axis_centers.md) | Center yang pernah dipakai di satu sisi, urut kode -- satu sumbu matriks. |
| [matrix_rows](functions/matrix_rows.md) | Potongan <tr> matriks, diambil halaman lewat htmx. |
| [project_detail](functions/project_detail.md) | One project read in three groups: where the money it used came from, what it received, and where its money went. |
| [project_flow_card](functions/project_flow_card.md) | The project flow's card, fetched by the page once it is open. |
| [project_flow_received](functions/project_flow_received.md) | The receipts behind one Received cell, for the popover that opens on it. |
| [project_log_rows](functions/project_log_rows.md) | One log table of a project (or of the entries that name none), fetched by htmx when a page number is clicked. |
| [side_entries_q](functions/side_entries_q.md) | The entries of one side of ``owner`` as a condition: its own column, and the direction and basis the side holds. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CASH_FLOW_DEFAULT_TAB](attributes/CASH_FLOW_DEFAULT_TAB.md) | Kunci tab bawaan halaman Cash Flow (`'timeline'`) dari entri pertama `CASH_FLOW_READINGS`. |
| [CASH_FLOW_READINGS](attributes/CASH_FLOW_READINGS.md) | Tuple definisi tiga tab pembacaan halaman Cash Flow (`timeline`, `flow`, `pivot`) beserta label dan rutenya. |
| [CENTER_ENTRY_FIELDS](attributes/CENTER_ENTRY_FIELDS.md) | Kamus pemetaan sisi center (`'cost'`, `'revenue'`) ke nama kolom ForeignKey pada `CashFlowEntry`. |
| [CENTER_LOG_PAGE_SIZE](attributes/CENTER_LOG_PAGE_SIZE.md) | Jumlah baris per halaman pada tabel log entri kas halaman detail center dan detail proyek (`10`). |
| [CENTER_LOG_SIDES](attributes/CENTER_LOG_SIDES.md) | Kamus konfigurasi dua tabel log pada halaman detail center (`'used'` dan `'funded'`) beserta kolom dan rutenya. |
| [CENTER_PAGE_PARAM](attributes/CENTER_PAGE_PARAM.md) | Nama parameter query string (`'cpage'`) untuk paginasi daftar center agar tidak bertabrakan dengan parameter halaman matriks. |
| [CENTER_ROW_PAGE_SIZE](attributes/CENTER_ROW_PAGE_SIZE.md) | Jumlah baris per halaman pada tabel daftar center (`10`). |
| [CENTER_SEARCH_LIMIT](attributes/CENTER_SEARCH_LIMIT.md) | Batas jumlah maksimum hasil pencarian center per permintaan pada combobox entri manual (`20`). |
| [CENTER_SLUG](attributes/CENTER_SLUG.md) | Slug modul (`'finance'`) yang dipakai untuk memeriksa hak akses tulis pengguna. |
| [CENTERED_SCHEDULE_PRESET](attributes/CENTERED_SCHEDULE_PRESET.md) | Kunci preset rentang tanggal simetris di sekitar hari ini (`'-30:30'`) yang dibentuk dari `DEFAULT_SCHEDULE_SPAN`. |
| [DEFAULT_SCHEDULE_PRESET](attributes/DEFAULT_SCHEDULE_PRESET.md) | Preset rentang tanggal bawaan (`'all'`) saat permintaan cash schedule tidak menyertakan parameter rentang. |
| [DEFAULT_SCHEDULE_SPAN](attributes/DEFAULT_SCHEDULE_SPAN.md) | Jumlah hari setengah lebar rentang tanggal bawaan di sekitar hari ini (`30`). |
| [ETL_HISTORY_AXES](attributes/ETL_HISTORY_AXES.md) | Tuple pasangan `(key, title)` sumbu agregasi yang ditampilkan pada halaman riwayat perubahan `etl_cashflow`. |
| [logger](attributes/logger.md) | Instance logger modul `finance.views` untuk mencatat error eksekusi perintah dan proses view. |
| [MATRIX_ACTUALITY_CHOICES](attributes/MATRIX_ACTUALITY_CHOICES.md) | Tuple nilai filter basis aktualitas entri yang diizinkan pada matriks (`'actual'`, `'planned'`, `'all'`). |
| [MATRIX_FILTER_KEYS](attributes/MATRIX_FILTER_KEYS.md) | Tuple kunci query string form filter tampilan Treasury Pivot matriks. |
| [MATRIX_ROW_PAGE_SIZE](attributes/MATRIX_ROW_PAGE_SIZE.md) | Jumlah baris cost center per potongan saat memuat baris matriks secara bertahap via htmx (`100`). |
| [MATRIX_SESSION_KEY](attributes/MATRIX_SESSION_KEY.md) | Kunci session untuk menyimpan query filter terakhir tampilan Treasury Pivot antar kunjungan. |
| [MATRIX_VIEW_FLOW](attributes/MATRIX_VIEW_FLOW.md) | Konstanta nilai parameter `view` untuk tampilan Project Flow (`'flow'`). |
| [MATRIX_VIEW_KEY](attributes/MATRIX_VIEW_KEY.md) | Nama parameter query string (`'view'`) untuk memilih mode tampilan matriks. |
| [MATRIX_VIEW_PIVOT](attributes/MATRIX_VIEW_PIVOT.md) | Konstanta nilai parameter `view` untuk tampilan Treasury Pivot (`'pivot'`). |
| [MATRIX_ZERO](attributes/MATRIX_ZERO.md) | Konstanta `Decimal('0.00')` untuk nilai awal penjumlahan sel dan total matriks. |
| [MAX_SCHEDULE_POINTS](attributes/MAX_SCHEDULE_POINTS.md) | Batas maksimum titik (`730`) yang dapat digambar pada grafik cash schedule dalam satu kali render. |
| [PIVOT_ONLY_KEYS](attributes/PIVOT_ONLY_KEYS.md) | Tuple kunci query string khusus Treasury Pivot untuk mengarahkan tautan lama ke mode pivot. |
| [PROJECT_LOG_SIDES](attributes/PROJECT_LOG_SIDES.md) | Kamus konfigurasi tiga tabel log arus kas aktual (`'funded'`, `'received'`, `'used'`) pada halaman detail proyek. |
| [RECEIVED_DETAIL_LIMIT](attributes/RECEIVED_DETAIL_LIMIT.md) | Batas panjang karakter teks voucher per baris pada popover rincian penerimaan proyek (`60`). |
| [SCHEDULE_MEMORY_KEYS](attributes/SCHEDULE_MEMORY_KEYS.md) | Tuple kunci query string filter Timeline (`'days'`, `'start'`, `'end'`) yang disimpan di session. |
| [SCHEDULE_RANGE_ALL](attributes/SCHEDULE_RANGE_ALL.md) | Konstanta nilai parameter `days` (`'all'`) yang meminta rentang seluruh entri kas tercatat. |
| [SCHEDULE_ROW_PAGE_SIZE](attributes/SCHEDULE_ROW_PAGE_SIZE.md) | Jumlah baris per halaman pada keempat tabel kuadran cash schedule (`10`). |
| [SCHEDULE_SESSION_KEY](attributes/SCHEDULE_SESSION_KEY.md) | Kunci session untuk menyimpan query filter terakhir tab Timeline antar kunjungan. |
| [UNPLACED_PROJECT](attributes/UNPLACED_PROJECT.md) | Objek `SimpleNamespace` penampung proyek tak dikenal (`pk=None`) untuk halaman entri kas tanpa proyek. |

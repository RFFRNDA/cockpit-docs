# Functions (finance.views)

| Function | Description |
| :--- | :--- |
| [bahan_banding_download](bahan_banding_download.md) | Workbook bahan banding yang sudah jadi, sebagai unduhan. |
| [bahan_banding_start](bahan_banding_start.md) | Nyalakan satu run bahan banding, lalu jawab tanpa menunggunya selesai. |
| [bahan_banding_status](bahan_banding_status.md) | Keadaan run bahan banding sekarang, sebagai JSON. Ditanyakan berulang. |
| [cash_flow](cash_flow.md) | One tab of the Cash Flow page. |
| [cash_flow_matrix_card](cash_flow_matrix_card.md) | Isi kartu matriks, diambil halaman lewat htmx sesudah ia terbuka. |
| [cash_schedule_coverage](cash_schedule_coverage.md) | Berapa entri yang tercatat seluruhnya, terlepas dari window yang dibuka. |
| [cash_schedule_data](cash_schedule_data.md) | JSON slice of the schedule: the entries themselves, plus the balances. |
| [cash_schedule_download_pages](cash_schedule_download_pages.md) | Daftar potongan berkas untuk menu tombol Download All. |
| [cash_schedule_lifetime](cash_schedule_lifetime.md) | Net cash flow over all recorded entries, not the page window. |
| [cash_schedule_rows](cash_schedule_rows.md) | Satu halaman baris untuk satu dari keempat tabel cash schedule. |
| [center_card](center_card.md) | Kartu daftar center utuh, diambil halamannya lewat htmx. |
| [center_create](center_create.md) | View CRUD untuk membuat baris `CenterData` baru lewat `CenterDataForm` dan kembali ke daftar center. |
| [center_delete](center_delete.md) | View CRUD untuk menghapus `CenterData` setelah memvalidasi bahwa center tidak dirujuk `CashFlowEntry` atau `CashFlowEntryOverride`. |
| [center_detail](center_detail.md) | Satu center dilihat dari kedua sisinya sekaligus. |
| [center_list](center_list.md) | Daftar center, satu untuk seluruh aplikasi. |
| [center_log_entries](center_log_entries.md) | Entri kas satu sisi sebuah `CenterData`, sebelum satu filter pun dipakai. |
| [center_log_rows](center_log_rows.md) | Satu tabel log saja, diambil halamannya lewat htmx. |
| [center_log_table_spec](center_log_table_spec.md) | Deklarasi tabel log entri kas untuk satu sisi. |
| [center_rows](center_rows.md) | Tabel daftar center saja, diambil halamannya lewat htmx. |
| [center_search](center_search.md) | Center yang cocok kata kunci, sumber daftar untuk dropdown entri manual. |
| [center_table_spec](center_table_spec.md) | Deklarasi tabel daftar center. |
| [center_update](center_update.md) | View CRUD untuk menyunting `CenterData` yang sudah ada lewat `CenterDataForm` dan kembali ke daftar center. |
| [currency_list](currency_list.md) | View untuk menampilkan daftar `Currency` beserta kurs terbarunya dengan fitur pencarian, filter simbol, dan paginasi. |
| [download_cash_schedule_excel](download_cash_schedule_excel.md) | Baris CashFlowEntry sebagai Excel, seluruhnya atau sebatas yang tersaring. |
| [download_center_log_excel](download_center_log_excel.md) | Entri kas satu center, kedua sisi sekaligus, sebagai Excel. |
| [download_import_template](download_import_template.md) | Serve template Excel hasil `import_cashflow --export-template`. |
| [download_matrix_excel](download_matrix_excel.md) | Matrix yang sedang tampil, sebagai .xlsx. |
| [download_matrix_pdf](download_matrix_pdf.md) | View untuk menyusun dan mengunduh Cost Center Financing Matrix terfilter dalam format PDF lanskap A4 (dalam miliar Rp). |
| [download_project_log_excel](download_project_log_excel.md) | The entries of one project, both sides, as Excel: the project page's two tables in one file. |
| [etl_cashflow_history](etl_cashflow_history.md) | Riwayat perbandingan sebelum/sesudah tiap run `etl_cashflow`. |
| [etl_cashflow_start](etl_cashflow_start.md) | Nyalakan satu run ETL, lalu jawab tanpa menunggunya selesai. |
| [etl_cashflow_status](etl_cashflow_status.md) | View JSON yang mengembalikan status run ETL cash flow terkini via `erp_run.status_view` bagi admin finance. |
| [etl_cron_toggle](etl_cron_toggle.md) | Nyalakan atau matikan sinkronisasi terjadwal. |
| [import_cash_flow](import_cash_flow.md) | View untuk mengunggah file Excel cash flow dengan konversi otomatis, simulasi dry-run, auto-create master data, dan panel sinkronisasi ETL. |
| [matrix_axis_centers](matrix_axis_centers.md) | Center yang pernah dipakai di satu sisi, urut kode -- satu sumbu matriks. |
| [matrix_rows](matrix_rows.md) | Potongan <tr> matriks, diambil halaman lewat htmx. |
| [project_detail](project_detail.md) | One project read in three groups: where the money it used came from, what it received, and where its money went. |
| [project_flow_card](project_flow_card.md) | The project flow's card, fetched by the page once it is open. |
| [project_flow_received](project_flow_received.md) | The receipts behind one Received cell, for the popover that opens on it. |
| [project_log_rows](project_log_rows.md) | One log table of a project (or of the entries that name none), fetched by htmx when a page number is clicked. |
| [side_entries_q](side_entries_q.md) | The entries of one side of ``owner`` as a condition: its own column, and the direction and basis the side holds. |

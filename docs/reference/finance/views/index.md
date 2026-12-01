# finance.views

## Definition

- **Type:** Module
- **Module:** Finance
- **Namespace:** `finance.views`

## Classes

| Class | Description |
| :--- | :--- |
| [CashFlowEntryDeleteView](classes/CashFlowEntryDeleteView/index.md) | - |
| [CashFlowEntryUpdateView](classes/CashFlowEntryUpdateView/index.md) | - |
| [CurrencyCreateView](classes/CurrencyCreateView/index.md) | - |
| [CurrencyDeleteView](classes/CurrencyDeleteView/index.md) | - |
| [CurrencyUpdateView](classes/CurrencyUpdateView/index.md) | - |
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
| [center_create](functions/center_create.md) | - |
| [center_delete](functions/center_delete.md) | - |
| [center_detail](functions/center_detail.md) | Satu center dilihat dari kedua sisinya sekaligus. |
| [center_list](functions/center_list.md) | Daftar center, satu untuk seluruh aplikasi. |
| [center_log_entries](functions/center_log_entries.md) | Entri kas satu sisi sebuah `CenterData`, sebelum satu filter pun dipakai. |
| [center_log_rows](functions/center_log_rows.md) | Satu tabel log saja, diambil halamannya lewat htmx. |
| [center_log_table_spec](functions/center_log_table_spec.md) | Deklarasi tabel log entri kas untuk satu sisi. |
| [center_rows](functions/center_rows.md) | Tabel daftar center saja, diambil halamannya lewat htmx. |
| [center_search](functions/center_search.md) | Center yang cocok kata kunci, sumber daftar untuk dropdown entri manual. |
| [center_table_spec](functions/center_table_spec.md) | Deklarasi tabel daftar center. |
| [center_update](functions/center_update.md) | - |
| [currency_list](functions/currency_list.md) | - |
| [download_cash_schedule_excel](functions/download_cash_schedule_excel.md) | Baris CashFlowEntry sebagai Excel, seluruhnya atau sebatas yang tersaring. |
| [download_center_log_excel](functions/download_center_log_excel.md) | Entri kas satu center, kedua sisi sekaligus, sebagai Excel. |
| [download_import_template](functions/download_import_template.md) | Serve template Excel hasil `import_cashflow --export-template`. |
| [download_matrix_excel](functions/download_matrix_excel.md) | Matrix yang sedang tampil, sebagai .xlsx. |
| [download_matrix_pdf](functions/download_matrix_pdf.md) | - |
| [download_project_log_excel](functions/download_project_log_excel.md) | The entries of one project, both sides, as Excel: the project page's two tables in one file. |
| [etl_cashflow_history](functions/etl_cashflow_history.md) | Riwayat perbandingan sebelum/sesudah tiap run `etl_cashflow`. |
| [etl_cashflow_start](functions/etl_cashflow_start.md) | Nyalakan satu run ETL, lalu jawab tanpa menunggunya selesai. |
| [etl_cashflow_status](functions/etl_cashflow_status.md) | - |
| [etl_cron_toggle](functions/etl_cron_toggle.md) | Nyalakan atau matikan sinkronisasi terjadwal. |
| [import_cash_flow](functions/import_cash_flow.md) | - |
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
| [CASH_FLOW_DEFAULT_TAB](attributes/CASH_FLOW_DEFAULT_TAB.md) | - |
| [CASH_FLOW_READINGS](attributes/CASH_FLOW_READINGS.md) | - |
| [CENTER_ENTRY_FIELDS](attributes/CENTER_ENTRY_FIELDS.md) | - |
| [CENTER_LOG_PAGE_SIZE](attributes/CENTER_LOG_PAGE_SIZE.md) | - |
| [CENTER_LOG_SIDES](attributes/CENTER_LOG_SIDES.md) | - |
| [CENTER_PAGE_PARAM](attributes/CENTER_PAGE_PARAM.md) | - |
| [CENTER_ROW_PAGE_SIZE](attributes/CENTER_ROW_PAGE_SIZE.md) | - |
| [CENTER_SEARCH_LIMIT](attributes/CENTER_SEARCH_LIMIT.md) | - |
| [CENTER_SLUG](attributes/CENTER_SLUG.md) | - |
| [CENTERED_SCHEDULE_PRESET](attributes/CENTERED_SCHEDULE_PRESET.md) | - |
| [DEFAULT_SCHEDULE_PRESET](attributes/DEFAULT_SCHEDULE_PRESET.md) | - |
| [DEFAULT_SCHEDULE_SPAN](attributes/DEFAULT_SCHEDULE_SPAN.md) | - |
| [ETL_HISTORY_AXES](attributes/ETL_HISTORY_AXES.md) | - |
| [logger](attributes/logger.md) | - |
| [MATRIX_ACTUALITY_CHOICES](attributes/MATRIX_ACTUALITY_CHOICES.md) | - |
| [MATRIX_FILTER_KEYS](attributes/MATRIX_FILTER_KEYS.md) | - |
| [MATRIX_ROW_PAGE_SIZE](attributes/MATRIX_ROW_PAGE_SIZE.md) | - |
| [MATRIX_SESSION_KEY](attributes/MATRIX_SESSION_KEY.md) | - |
| [MATRIX_VIEW_FLOW](attributes/MATRIX_VIEW_FLOW.md) | - |
| [MATRIX_VIEW_KEY](attributes/MATRIX_VIEW_KEY.md) | - |
| [MATRIX_VIEW_PIVOT](attributes/MATRIX_VIEW_PIVOT.md) | - |
| [MATRIX_ZERO](attributes/MATRIX_ZERO.md) | - |
| [MAX_SCHEDULE_POINTS](attributes/MAX_SCHEDULE_POINTS.md) | - |
| [PIVOT_ONLY_KEYS](attributes/PIVOT_ONLY_KEYS.md) | - |
| [PROJECT_LOG_SIDES](attributes/PROJECT_LOG_SIDES.md) | - |
| [RECEIVED_DETAIL_LIMIT](attributes/RECEIVED_DETAIL_LIMIT.md) | - |
| [SCHEDULE_MEMORY_KEYS](attributes/SCHEDULE_MEMORY_KEYS.md) | - |
| [SCHEDULE_RANGE_ALL](attributes/SCHEDULE_RANGE_ALL.md) | - |
| [SCHEDULE_ROW_PAGE_SIZE](attributes/SCHEDULE_ROW_PAGE_SIZE.md) | - |
| [SCHEDULE_SESSION_KEY](attributes/SCHEDULE_SESSION_KEY.md) | - |
| [UNPLACED_PROJECT](attributes/UNPLACED_PROJECT.md) | - |

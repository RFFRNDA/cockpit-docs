# Account Payable

Referensi namespace di dalam modul **Account Payable**.

## Namespaces

| Namespace | Description |
| :--- | :--- |
| [account_payable.models](models/index.md) | Mendefinisikan model ORM Django, QuerySet dan Manager kustom, kelas NamedTuple, serta aturan domain utama untuk pencatatan AP, installment, proposal pembayaran, approval matrix, instrumen LC/SKBDN, Obligo, dan rekap penggunaan fasilitas. |
| [account_payable.services](services/index.md) | Paket kosong pengelompokan modul layanan logika bisnis, impor data, validasi, dan analitik untuk aplikasi Account Payable. |
| [account_payable.services.abc_analytics](services.abc_analytics/index.md) | Menyediakan `ABCAnalyticsService` untuk mengelompokkan vendor ke kelas Pareto A, B, dan C beserta jumlah vendor dan total nominalnya. |
| [account_payable.services.attention](services.attention/index.md) | What waits for Treasury to look at, for the attention page and the count on the AP list. |
| [account_payable.services.batch_import](services.batch_import/index.md) | A weekly list of ERP payment numbers into a payment proposal. |
| [account_payable.services.benford_analytics](services.benford_analytics/index.md) | Menyediakan `BenfordAnalyticsService` untuk membandingkan distribusi digit pertama nominal AP bernilai positif dengan distribusi teoretis Hukum Benford. |
| [account_payable.services.btd_ver](services.btd_ver/index.md) | The BTD/VER number inside a Check No: what vendors and other divisions quote when they ask about a payment. |
| [account_payable.services.check_no_dates](services.check_no_dates/index.md) | A due date written in a Check No, read when a termin is made and never guessed. |
| [account_payable.services.commitment_analytics](services.commitment_analytics/index.md) | Menyediakan `CommitmentAnalyticsService` dan fungsi agregasi untuk menghitung komitmen pembayaran `Installment` berstatus pending dalam berbagai rentang waktu. |
| [account_payable.services.concentration_analytics](services.concentration_analytics/index.md) | Menyediakan `ConcentrationAnalyticsService` yang membungkus analisis konsentrasi Pareto vendor dari `VendorAnalyticsService`. |
| [account_payable.services.currency_analytics](services.currency_analytics/index.md) | Menyediakan `CurrencyAnalyticsService` untuk merangkum jumlah entri, total nominal, dan eksposur `APEntry` per mata uang. |
| [account_payable.services.data_quality](services.data_quality/index.md) | Menyediakan `DataQualityService` untuk memeriksa kelengkapan field, duplikasi data atau nomor dokumen, mata uang tidak dikenal, nominal tidak valid, dan tanggal tidak valid pada `APEntry`. |
| [account_payable.services.document_key](services.document_key/index.md) | The identity of an LC/SKBDN document, shared by the Excel import and the ERP sync. |
| [account_payable.services.duplicate_analytics](services.duplicate_analytics/index.md) | Pairs of APs that look like the same bill, found when they are read. |
| [account_payable.services.erp_partner](services.erp_partner/index.md) | The ERP partners that received a payment: one `ErpPartner` each, made and renamed by the sync. |
| [account_payable.services.executive_kpi](services.executive_kpi/index.md) | Menyediakan `ExecutiveKPIService` untuk menghitung ringkasan KPI eksekutif AP beserta rincian per status pembayaran dan mata uang dalam dua query. |
| [account_payable.services.executive_narrative](services.executive_narrative/index.md) | Menyediakan `ExecutiveNarrativeService` untuk menyusun narasi ringkas eksekutif atas total AP berstatus open dan jumlah vendor beserta rekomendasi operasionalnya. |
| [account_payable.services.facility_usage](services.facility_usage/index.md) | How much of a facility's limit the bank's lists say is used on a day, and what is left of it. |
| [account_payable.services.facility_usage_check](services.facility_usage_check/index.md) | Does a document of the bank's recap have its AP, and does ERP bear out what the bank says of its UPAS? |
| [account_payable.services.facility_usage_import](services.facility_usage_import/index.md) | The recap of SKBDN and bank guarantees from the Biro Fasilitas Bank, read from a `.xlsx` and saved whole or not at all. |
| [account_payable.services.forecast_analytics](services.forecast_analytics/index.md) | Menyediakan `ForecastAnalyticsService` untuk memproyeksikan kebutuhan kas mendatang dari `Installment` berstatus pending secara mingguan dan bulanan. |
| [account_payable.services.instrument_import](services.instrument_import/index.md) | LC and SKBDN payables from treasury's Excel file. |
| [account_payable.services.obligo_check](services.obligo_check/index.md) | Does the BTD of an Obligo line appear on a payment, and on a payment of the same vendor? |
| [account_payable.services.obligo_import](services.obligo_import/index.md) | A pasted Obligo sheet: read line by line, then saved whole or not at all. |
| [account_payable.services.recommendation_engine](services.recommendation_engine/index.md) | Menyediakan `RecommendationEngineService` untuk menghasilkan rekomendasi kepatuhan dan tindakan berdasarkan jumlah AP bernilai tinggi dan AP berstatus open. |
| [account_payable.services.request_numbers](services.request_numbers/index.md) | Whole numbers read from request text (a page number, an id), shared by the pages that take them from an address. |
| [account_payable.services.risk_analytics](services.risk_analytics/index.md) | Risk score of each AP, computed when it is read. |
| [account_payable.services.scf](services.scf/index.md) | Is an AP paid with supply chain finance: does a BTD/VER number on one of its payments stand on a line of an Obligo list? |
| [account_payable.services.table_import](services.table_import/index.md) | What every Excel import of this app does the same way: read the sheet, number its rows, keep all of it or none. |
| [account_payable.services.vendor_analytics](services.vendor_analytics/index.md) | Menyediakan `VendorAnalyticsService` untuk menganalisis vendor teratas, frekuensi transaksi, rata-rata nilai, tren bulanan, dan konsentrasi Pareto vendor dari `APEntry`. |
| [account_payable.services.vendor_lookalikes](services.vendor_lookalikes/index.md) | Vendors whose names read alike, for Treasury to say whether they are one vendor (the attention page). |
| [account_payable.services.vendor_matching](services.vendor_matching/index.md) | Vendor dari nama bebas: satu aturan, dipakai ETL AP, jalur CSV import, dan impor LC/SKBDN. |
| [account_payable.views](views/index.md) | Mendefinisikan view Django, spesifikasi tabel, filter, dan endpoint halaman maupun API untuk ledger AP, register instrumen, proposal pembayaran, approval matrix, verifikasi vendor, Needs attention, dan dashboard analitik. |

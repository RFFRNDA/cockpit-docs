# Functions (gl_analytics.views)

| Function | Description |
| :--- | :--- |
| [all_entries](all_entries.md) | View GET untuk menampilkan seluruh entri `GLEntry` lengkap dengan pencarian kolom, filter rentang, pengurutan, dan paginasi. |
| [check_empty](check_empty.md) | Render the empty state when the ledger has no rows. |
| [check_entries_exist](check_entries_exist.md) | Helper untuk memeriksa apakah tabel `GLEntry` telah berisi minimal satu baris data. |
| [code_after_slash](code_after_slash.md) | The code in an export column shaped `<name>/<code>` (`Project/Code`, `Cost Center/Code`); None without a '/'. |
| [entry_detail](entry_detail.md) | View GET untuk menampilkan halaman detail satu baris `GLEntry` atau halaman empty state jika ledger kosong. |
| [get_page_obj](get_page_obj.md) | Helper paginasi untuk memotong queryset atau list menjadi objek halaman `Paginator` dengan opsi reuse `count`. |
| [level_10_funding](level_10_funding.md) | View analitik GL Level 10 untuk menganalisis total debit dan kredit per `fund_code` dengan filter pencarian dan paginasi. |
| [level_11_currency](level_11_currency.md) | View analitik GL Level 11 untuk meringkas total debit per mata uang dan daftar transaksi valuta asing non-IDR. |
| [level_12_payments](level_12_payments.md) | View analitik GL Level 12 untuk menghitung rata-rata, total, dan jumlah transaksi GL yang memiliki `number_payment`. |
| [level_13_fraud](level_13_fraud.md) | View analitik GL Level 13 untuk mendeteksi transaksi duplikat, bernilai di atas 1 miliar, akhir pekan, dan kelipatan jutaan. |
| [level_14_evm](level_14_evm.md) | View analitik GL Level 14 untuk menghitung dan memfilter metrik EVM (`PV`, `EV`, `AC`, `CPI`, `SPI`) per proyek dari total debit GL. |
| [level_15_executive](level_15_executive.md) | View analitik GL Level 15 (Executive Dashboard) yang menampilkan ringkasan belanja, pendapatan, saldo bersih, dan metrik EVM proyek. |
| [level_1_data_quality](level_1_data_quality.md) | View analitik GL Level 1 untuk menghitung persentase data kosong pada kolom penting seperti partner, WBS, cost center, dan fund code. |
| [level_2_financials](level_2_financials.md) | View analitik GL Level 2 untuk menyusun neraca saldo (trial balance) per akun, selisih keseimbangan, dan tren bulanan debit-kredit. |
| [level_3_projects](level_3_projects.md) | View analitik GL Level 3 untuk menganalisis pendapatan, biaya, laba bersih tahunan dan bulanan, serta pivot biaya proyek per akun. |
| [level_4_wbs](level_4_wbs.md) | View analitik GL Level 4 untuk menganalisis biaya per WBS, status overrun bulan terbaru terhadap rata-rata, dan heatmap bulanan WBS. |
| [level_5_cost_centers](level_5_cost_centers.md) | View analitik GL Level 5 untuk merangkum total debit per cost center dan menyusun heatmap pengeluaran bulanan cost center. |
| [level_6_vendors](level_6_vendors.md) | View analitik GL Level 6 untuk mengurutkan vendor berdasarkan total pembayaran debit, frekuensi entri, dan rata-rata nilai transaksi. |
| [level_7_procurement](level_7_procurement.md) | View analitik GL Level 7 untuk menghitung total belanja debit dan frekuensi transaksi per kategori pengadaan berdasarkan `label`. |
| [level_8_cash_flow](level_8_cash_flow.md) | View analitik GL Level 8 untuk menganalisis aliran debit, kredit, dan arus bersih bulanan pada akun `Cash` atau `Bank`. |
| [level_9_journals](level_9_journals.md) | View analitik GL Level 9 untuk merangkum total debit dan jumlah entri pada masing-masing jenis jurnal pembukuan. |

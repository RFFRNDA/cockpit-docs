# Methods (SupplyChainFinancingTranche)

| Method | Description |
| :--- | :--- |
| [clean](clean.md) | Memvalidasi kesamaan proyek dan kebutuhan antara `facility`, `price_deal`, `purchase_order`, dan `scm_requirement`, serta memastikan `funding_amount` tidak melebihi `remaining_headroom` saat pembuatan baru. |
| [save](save.md) | Mengisi otomatis `funding_amount`, `currency`, dan `yard_maturity_date` bila kosong, lalu mengunci `ProjectFinancingFacility` saat pembuatan baru dan menjalankan `full_clean()` sebelum menyimpan dalam transaksi atomik. |

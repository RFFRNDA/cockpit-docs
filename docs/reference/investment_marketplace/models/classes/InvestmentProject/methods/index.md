# Methods (InvestmentProject)

| Method | Description |
| :--- | :--- |
| [clean](clean.md) | Memvalidasi urutan `start_date` dan `end_date`, kesesuaian proyek pada `purchase_order` dengan `project`, serta batas maksimum `funding_target` sebesar 70% dari `po_amount`. |
| [get_funding_stage_display](get_funding_stage_display.md) | Mengembalikan label tampilan stage pendanaan (`FUNDED_LABEL` saat terpenuhi penuh, atau label dari `status`). |
| [save](save.md) | Menjalankan `full_clean()` untuk memvalidasi seluruh aturan model sebelum menyimpan instance `InvestmentProject`. |

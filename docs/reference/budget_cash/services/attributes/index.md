# Attributes (budget_cash.services)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [FORECAST_MONTHS](FORECAST_MONTHS.md) | - | Jumlah bulan rencana kas ke depan (`3`) yang ditampilkan dan diperiksa potensi saldo negatifnya. |
| [GAP_LATE](GAP_LATE.md) | - | Label kesenjangan WBS `'keterlambatan'` saat node yang sudah waktunya mulai belum memiliki `actual_start`. |
| [GAP_PROGRESS](GAP_PROGRESS.md) | - | Label kesenjangan WBS `'progres vs biaya'` saat node belum memiliki persentase progres (`progress_pct`). |
| [GAP_TIMING](GAP_TIMING.md) | - | Label kesenjangan WBS `'timing pekerjaan'` saat node belum memiliki tanggal rencana mulai dan selesai yang bervariasi. |
| [UNALLOCATED_ALERT_PCT](UNALLOCATED_ALERT_PCT.md) | - | Ambang batas persentase komitmen unallocated (`Decimal('10')`) untuk memicu peringatan pada ringkasan proyek. |
| [WBS_FIELDS](WBS_FIELDS.md) | - | Tuple definisi enam kolom WBS (`key`, `label`, filter `Q`) yang dievaluasi keterisiannya untuk jadwal dan progres. |
| [ZERO](ZERO.md) | - | Konstanta `Decimal('0.00')` sebagai nilai awal penjumlahan dan angka dasar layanan Budget and Cash. |

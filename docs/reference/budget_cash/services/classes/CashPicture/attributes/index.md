# Attributes (CashPicture)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ap_open_entries](ap_open_entries.md) | `int` | Jumlah dokumen `APEntry` proyek yang masih terbuka. |
| [ap_skipped_no_rate](ap_skipped_no_rate.md) | `int` | Jumlah dokumen AP yang dilewati dari proyeksi karena mata uangnya belum memiliki kurs. |
| [ap_unpaid](ap_unpaid.md) | `Decimal` | Total sisa utang AP proyek yang belum dibayar dalam IDR. |
| [cash_rows_without_rate](cash_rows_without_rate.md) | `int` | Jumlah baris `CashFlowEntry` proyek yang dilewati karena mata uangnya belum memiliki kurs. |
| [first_negative](first_negative.md) | `date \| None` | Tanggal bulan pertama dalam horizon prakiraan ketika posisi kas bersih diprakirakan negatif, atau `None`. |
| [last_cash_update](last_cash_update.md) | `object` | Timestamp `updated_at` terbaru dari entri kas proyek, atau `None`. |
| [lowest_forecast](lowest_forecast.md) | `Decimal \| None` | Nilai posisi kas bersih terendah selama horizon bulan prakiraan ke depan, atau `None`. |
| [months](months.md) | `list[CashMonth]` | Daftar objek `CashMonth` berurutan hingga akhir horizon `FORECAST_MONTHS`. |
| [position_today](position_today.md) | `Decimal` | Posisi kas bersih aktual proyek hingga bulan berjalan dari selisih `in_actual - out_actual`. |

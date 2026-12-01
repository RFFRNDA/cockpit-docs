# CashPicture

Dataclass gambaran posisi kas proyek beserta deret bulanan `CashMonth`, AP terbuka, dan titik kas terendah proyeksi.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class CashPicture(months: list[CashMonth], position_today: Decimal, ap_unpaid: Decimal, ap_open_entries: int, ap_skipped_no_rate: int, lowest_forecast: Decimal | None, first_negative: date | None, cash_rows_without_rate: int, last_cash_update: object = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ap_open_entries](attributes/ap_open_entries.md) | Jumlah dokumen `APEntry` proyek yang masih terbuka. |
| [ap_skipped_no_rate](attributes/ap_skipped_no_rate.md) | Jumlah dokumen AP yang dilewati dari proyeksi karena mata uangnya belum memiliki kurs. |
| [ap_unpaid](attributes/ap_unpaid.md) | Total sisa utang AP proyek yang belum dibayar dalam IDR. |
| [cash_rows_without_rate](attributes/cash_rows_without_rate.md) | Jumlah baris `CashFlowEntry` proyek yang dilewati karena mata uangnya belum memiliki kurs. |
| [first_negative](attributes/first_negative.md) | Tanggal bulan pertama dalam horizon prakiraan ketika posisi kas bersih diprakirakan negatif, atau `None`. |
| [last_cash_update](attributes/last_cash_update.md) | Timestamp `updated_at` terbaru dari entri kas proyek, atau `None`. |
| [lowest_forecast](attributes/lowest_forecast.md) | Nilai posisi kas bersih terendah selama horizon bulan prakiraan ke depan, atau `None`. |
| [months](attributes/months.md) | Daftar objek `CashMonth` berurutan hingga akhir horizon `FORECAST_MONTHS`. |
| [position_today](attributes/position_today.md) | Posisi kas bersih aktual proyek hingga bulan berjalan dari selisih `in_actual - out_actual`. |

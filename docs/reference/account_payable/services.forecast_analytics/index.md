# account_payable.services.forecast_analytics

Menyediakan `ForecastAnalyticsService` untuk memproyeksikan kebutuhan kas mendatang dari `Installment` berstatus pending secara mingguan dan bulanan.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.forecast_analytics`

## Classes

| Class | Description |
| :--- | :--- |
| [ForecastAnalyticsService](classes/ForecastAnalyticsService/index.md) | Layanan analitik untuk menghitung proyeksi arus kas keluar dari `Installment` pending secara mingguan dan bulanan. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [SUMS_PER_QUERY](attributes/SUMS_PER_QUERY.md) | Batas jumlah agregasi `Sum` rentang waktu (`200`) yang dikirim per satu query pada `_pending_sums`. |

# ForecastAnalyticsService

Layanan analitik untuk menghitung proyeksi arus kas keluar dari `Installment` pending secara mingguan dan bulanan.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.forecast_analytics`

```python
class ForecastAnalyticsService
```

## Methods

| Method | Description |
| :--- | :--- |
| [monthly_forecast](methods/monthly_forecast.md) | Mengembalikan label bulan dan total nominal `Installment` berstatus pending yang jatuh tempo pada tiap bulan selama `periods` ke depan. |
| [weekly_forecast](methods/weekly_forecast.md) | Mengembalikan label minggu dan total nominal `Installment` berstatus pending yang jatuh tempo pada tiap minggu selama `periods` ke depan. |

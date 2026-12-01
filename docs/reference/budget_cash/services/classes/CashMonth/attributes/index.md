# Attributes (CashMonth)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [in_actual](in_actual.md) | `Decimal` | Total arus kas masuk aktual pada bulan ini dalam IDR. |
| [in_plan](in_plan.md) | `Decimal` | Total rencana arus kas masuk pada bulan ini dalam IDR. |
| [in_plan_ahead](in_plan_ahead.md) | `Decimal` | Total rencana arus kas masuk yang bertanggal setelah hari ini pada bulan ini dalam IDR. |
| [is_forecast](is_forecast.md) | `bool` | Penanda boolean apakah bulan ini termasuk bulan berjalan dan horizon prakiraan (`True`) atau histori aktual (`False`). |
| [month](month.md) | `date` | Objek `date` tanggal 1 bulan yang diwakili entri kas bulanan ini. |
| [net_position](net_position.md) | `Decimal \| None` | Posisi saldo kas bersih kumulatif pada akhir bulan ini dalam IDR, atau `None` sebelum dihitung. |
| [out_actual](out_actual.md) | `Decimal` | Total arus kas keluar aktual pada bulan ini dalam IDR. |
| [out_ap_due](out_ap_due.md) | `Decimal` | Total sisa utang AP yang jatuh tempo pada bulan ini dalam IDR. |
| [out_plan](out_plan.md) | `Decimal` | Total rencana arus kas keluar pada bulan ini dalam IDR. |
| [out_plan_ahead](out_plan_ahead.md) | `Decimal` | Total rencana arus kas keluar yang bertanggal setelah hari ini pada bulan ini dalam IDR. |

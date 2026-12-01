# CashMonth

Dataclass ringkasan arus kas aktual, rencana, utang AP jatuh tempo, dan posisi kas bersih untuk satu bulan.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class CashMonth(month: date, in_actual: Decimal = ZERO, out_actual: Decimal = ZERO, in_plan: Decimal = ZERO, out_plan: Decimal = ZERO, in_plan_ahead: Decimal = ZERO, out_plan_ahead: Decimal = ZERO, out_ap_due: Decimal = ZERO, net_position: Decimal | None = None, is_forecast: bool = False)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [in_actual](attributes/in_actual.md) | Total arus kas masuk aktual pada bulan ini dalam IDR. |
| [in_plan](attributes/in_plan.md) | Total rencana arus kas masuk pada bulan ini dalam IDR. |
| [in_plan_ahead](attributes/in_plan_ahead.md) | Total rencana arus kas masuk yang bertanggal setelah hari ini pada bulan ini dalam IDR. |
| [is_forecast](attributes/is_forecast.md) | Penanda boolean apakah bulan ini termasuk bulan berjalan dan horizon prakiraan (`True`) atau histori aktual (`False`). |
| [month](attributes/month.md) | Objek `date` tanggal 1 bulan yang diwakili entri kas bulanan ini. |
| [net_position](attributes/net_position.md) | Posisi saldo kas bersih kumulatif pada akhir bulan ini dalam IDR, atau `None` sebelum dihitung. |
| [out_actual](attributes/out_actual.md) | Total arus kas keluar aktual pada bulan ini dalam IDR. |
| [out_ap_due](attributes/out_ap_due.md) | Total sisa utang AP yang jatuh tempo pada bulan ini dalam IDR. |
| [out_plan](attributes/out_plan.md) | Total rencana arus kas keluar pada bulan ini dalam IDR. |
| [out_plan_ahead](attributes/out_plan_ahead.md) | Total rencana arus kas keluar yang bertanggal setelah hari ini pada bulan ini dalam IDR. |

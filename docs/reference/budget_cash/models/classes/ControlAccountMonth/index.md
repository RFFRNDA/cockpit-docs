# ControlAccountMonth

Komitmen dan realisasi satu control account dalam satu bulan (WIB).

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.models`
- **Bases:** `models.Model`

```python
class ControlAccountMonth
```

## Remarks

Committed = nilai baris PO yang disetujui, pada bulan PO disetujui (atau dibuat,
kalau tanggal persetujuannya kosong). Actual = baris vendor bill ter-posting,
pada bulan tanggal bill-nya; refund mengurangi. Diganti utuh per proyek tiap
ETL jalan, karena dokumen bisa berpindah bulan atau baris IPP.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_idr](attributes/actual_idr.md) | - |
| [committed_idr](attributes/committed_idr.md) | - |
| [control_account](attributes/control_account.md) | - |
| [month](attributes/month.md) | - |
| [objects](attributes/objects.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

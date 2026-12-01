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
| [actual_idr](attributes/actual_idr.md) | DecimalField total nilai realisasi vendor bill ter-posting (dikurangi refund) pada bulan terkait dalam IDR. |
| [committed_idr](attributes/committed_idr.md) | DecimalField total nilai komitmen baris PO yang disetujui pada bulan terkait dalam IDR. |
| [control_account](attributes/control_account.md) | ForeignKey (`CASCADE`) ke `ControlAccount` pemilik agregat bulanan ini. |
| [month](attributes/month.md) | DateField tanggal hari pertama bulan agregasi komitmen dan realisasi. |
| [objects](attributes/objects.md) | Manager default `ControlAccountMonth` berbasis `GuardedQuerySet`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada pasangan `control_account` dan `month` serta urutan kronologisnya. |

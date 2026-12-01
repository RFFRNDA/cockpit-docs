# LeadTime

Median days from PO to arrival at PAL for one class, over every work group the ERP saw arrive.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class LeadTime
```

## Remarks

A snapshot of the ERP, rewritten on every ETL run like the monthly figures:
it moves as more material arrives.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [lead_class](attributes/lead_class.md) | Kode kelas lead time unik yang merujuk pilihan pada `LeadClass`. |
| [max_days](attributes/max_days.md) | Jumlah hari lead time maksimum di antara work group yang tiba pada kelas ini. |
| [median_days](attributes/median_days.md) | Nilai median hari dari PO hingga kedatangan di galangan untuk kelas lead time ini. |
| [min_days](attributes/min_days.md) | Jumlah hari lead time minimum di antara work group yang tiba pada kelas ini. |
| [objects](attributes/objects.md) | Manager model yang menggunakan `GuardedQuerySet` untuk kueri `LeadTime`. |
| [population](attributes/population.md) | Jumlah total work group dalam kelas ini, baik yang sudah tiba maupun belum. |
| [sample_size](attributes/sample_size.md) | Jumlah work group yang memiliki data tanggal lengkap untuk menghitung median. |
| [synced_at](attributes/synced_at.md) | Waktu pembaruan terakhir catatan `LeadTime` oleh proses ETL. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

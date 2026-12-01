# ProgressReport

Model catatan laporan berkala kenaikan progres fisik untuk sebuah `ShipElement`.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.models`
- **Bases:** `models.Model`

```python
class ProgressReport
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [current_progress](attributes/current_progress.md) | Nilai persentase progres kumulatif elemen setelah laporan ini ditambahkan. |
| [element](attributes/element.md) | FK ke `ShipElement` yang dilaporkan progresnya. |
| [notes](attributes/notes.md) | Rincian progres atau kendala yang ditemukan saat pelaporan. |
| [progress_increment](attributes/progress_increment.md) | Kenaikan persentase progres yang ditambahkan pada laporan ini. |
| [report_date](attributes/report_date.md) | Tanggal pembuatan laporan progres yang diisi otomatis saat dibuat. |
| [reported_by](attributes/reported_by.md) | FK opsional ke akun pengguna yang melaporkan progres. |

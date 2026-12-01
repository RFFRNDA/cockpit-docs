# ProgressReport

Model laporan progres berkala pada satu StrategicDirection.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.models`
- **Bases:** `models.Model`

```python
class ProgressReport
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [current_progress](attributes/current_progress.md) | Persentase progres kumulatif yang dicatat pada laporan ini. |
| [element](attributes/element.md) | Relasi ke StrategicDirection yang dilaporkan progresnya. |
| [notes](attributes/notes.md) | Catatan opsional mengenai detail progres atau kendala yang ditemui. |
| [progress_increment](attributes/progress_increment.md) | Penambahan persentase progres pada laporan ini dengan nilai bawaan 0. |
| [report_date](attributes/report_date.md) | Tanggal pembuatan laporan yang diisi otomatis saat dibuat. |
| [reported_by](attributes/reported_by.md) | Relasi ke pengguna yang melaporkan progres. |

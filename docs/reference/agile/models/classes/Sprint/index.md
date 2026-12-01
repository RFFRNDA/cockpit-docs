# Sprint

Model iterasi waktu (sprint) dalam satu Project Scrum lengkap dengan tujuan, rentang tanggal, status, dan kapasitas story points.

## Definition

- **Type:** Class
- **Namespace:** `agile.models`
- **Bases:** `TimeStampedModel`

```python
class Sprint
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [capacity_story_points](attributes/capacity_story_points.md) | Kapasitas total story points yang direncanakan pada sprint dengan bawaan 0. |
| [end_date](attributes/end_date.md) | Tanggal berakhirnya sprint. |
| [goal](attributes/goal.md) | Tujuan opsional yang ingin dicapai pada sprint. |
| [name](attributes/name.md) | Nama sprint. |
| [project](attributes/project.md) | Relasi ke Project Scrum pemilik sprint. |
| [start_date](attributes/start_date.md) | Tanggal dimulainya sprint. |
| [status](attributes/status.md) | Status sprint berdasarkan Sprint.Status dengan bawaan Planning. |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | A sprint moves to another project only once no story of the old one is in it. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model untuk mengurutkan sprint dari start_date terbaru. |
| `Status` | Pilihan status sprint yaitu Planning, Active, dan Completed. |

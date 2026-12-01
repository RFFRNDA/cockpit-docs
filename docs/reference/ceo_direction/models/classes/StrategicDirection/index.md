# StrategicDirection

Model inisiatif atau arah strategis beserta jadwal rencana, realisasi, anggaran, kesiapan, dan status kesehatannya.

## Definition

- **Type:** Class
- **Namespace:** `ceo_direction.models`
- **Bases:** `models.Model`

```python
class StrategicDirection
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | Realisasi pengeluaran biaya saat ini dengan nilai bawaan 0. |
| [actual_end_date](attributes/actual_end_date.md) | Tanggal selesai realisasi pelaksanaan arah strategis yang bersifat opsional. |
| [actual_start_date](attributes/actual_start_date.md) | Tanggal mulai realisasi pelaksanaan arah strategis yang bersifat opsional. |
| [budgeted_cost](attributes/budgeted_cost.md) | Anggaran biaya yang dialokasikan untuk arah strategis ini. |
| [category](attributes/category.md) | Kategori arah strategis berdasarkan pilihan CategoryChoices dengan bawaan Other. |
| [component_name](attributes/component_name.md) | Nama inisiatif atau arah strategis. |
| [critical_path](attributes/critical_path.md) | Penanda boolean apakah arah strategis ini bersifat mission critical. |
| [health_status](attributes/health_status.md) | Status kesehatan pelaksanaan berdasarkan pilihan HealthStatusChoices dengan bawaan On Track. |
| [latest_completed_stage](attributes/latest_completed_stage.md) | Properti yang mengembalikan nama tahapan terakhir berstatus Completed atau 'Ideation' jika belum ada. |
| [lead_engineer](attributes/lead_engineer.md) | Relasi ke pengguna penanggung jawab atau Lead Executive arah strategis. |
| [material_status](attributes/material_status.md) | Status persetujuan arah strategis berdasarkan pilihan ApprovalStatusChoices dengan bawaan Draft. |
| [plan_end_date](attributes/plan_end_date.md) | Tanggal target penyelesaian sesuai rencana awal. |
| [plan_start_date](attributes/plan_start_date.md) | Tanggal mulai pelaksanaan sesuai rencana awal. |
| [progress](attributes/progress.md) | Completion percentage: the cumulative progress of the latest report, 0 before any. |
| [quality_clear](attributes/quality_clear.md) | Penanda boolean apakah arah strategis telah mendapat pengesahan formal dari dewan. |
| [task_id](attributes/task_id.md) | Kode pengenal unik arah strategis dengan nilai bawaan UUID. |
| [weightage](attributes/weightage.md) | Bobot dampak arah strategis dalam persen antara 0 hingga 100. |

## Methods

| Method | Description |
| :--- | :--- |
| [file_report](methods/file_report.md) | Save `report` on this direction with its cumulative progress, the increment applied and clamped to 0-100. |
| [initialize_lifecycle](methods/initialize_lifecycle.md) | Membuat tahapan ProcessStage awal untuk objek ini melalui fungsi initialize_lifecycles. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `ApprovalStatusChoices` | Pilihan status persetujuan yaitu Draft, In Review, Approved, dan Rejected. |
| `CategoryChoices` | Pilihan kategori inisiatif strategis seperti Revenue Growth, Cost Optimization, Market Expansion, dan lainnya. |
| `HealthStatusChoices` | Pilihan status kesehatan pelaksanaan yaitu On Track, Warning, dan At Risk. |

# ShipElement

Model elemen atau komponen kapal yang dipantau jadwal, bobot, kesiapan material, QC, biaya, dan status kesehatannya.

## Definition

- **Type:** Class
- **Namespace:** `monitoring.models`
- **Bases:** `models.Model`

```python
class ShipElement
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_cost](attributes/actual_cost.md) | Biaya aktual yang telah dikeluarkan pada elemen. |
| [actual_end_date](attributes/actual_end_date.md) | Tanggal aktual pekerjaan elemen dinyatakan selesai. |
| [actual_start_date](attributes/actual_start_date.md) | Tanggal aktual dimulainya pengerjaan elemen. |
| [budgeted_cost](attributes/budgeted_cost.md) | Anggaran biaya yang dialokasikan untuk elemen. |
| [category](attributes/category.md) | FK opsional ke `Category` yang menentukan tahapan lifecycle bawaan elemen. |
| [component_name](attributes/component_name.md) | Nama komponen atau elemen spesifik kapal. |
| [critical_path](attributes/critical_path.md) | Penanda boolean apakah keterlambatan elemen ini menunda pengiriman akhir. |
| [health_status](attributes/health_status.md) | Status kesehatan jadwal/risiko elemen berdasarkan `HealthStatusChoices` dengan bawaan `GREEN`. |
| [latest_completed_stage](attributes/latest_completed_stage.md) | Properti yang mengembalikan nama tahap `Completed` terakhir, atau 'Pre-Implementation' bila belum ada. |
| [lead_engineer](attributes/lead_engineer.md) | FK opsional ke akun pengguna `lead_engineer` penanggung jawab elemen. |
| [material_status](attributes/material_status.md) | Status kesiapan material elemen berdasarkan `MaterialStatusChoices` dengan bawaan `PENDING`. |
| [plan_end_date](attributes/plan_end_date.md) | Tanggal target penyelesaian dasar (`baseline`) elemen. |
| [plan_start_date](attributes/plan_start_date.md) | Tanggal mulai dasar (`baseline`) elemen. |
| [progress](attributes/progress.md) | Persentase penyelesaian fisik elemen (0 sampai 100). |
| [quality_clear](attributes/quality_clear.md) | Penanda boolean apakah komponen telah lolos inspeksi QC. |
| [task_id](attributes/task_id.md) | Kode identifikasi unik elemen (bawaan UUID bila tidak diisi), misalnya 'STR-HUL-001'. |
| [weightage](attributes/weightage.md) | Bobot kontribusi elemen dalam persen terhadap penyelesaian total proyek. |

## Methods

| Method | Description |
| :--- | :--- |
| [initialize_lifecycle](methods/initialize_lifecycle.md) | Membuat seluruh `ProcessStage` awal untuk elemen ini melalui `initialize_lifecycles([self])`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `HealthStatusChoices` | Pilihan `TextChoices` untuk status kesehatan elemen (`Green`/`On Track`, `Yellow`/`Warning`, `Red`/`Delayed`). |
| `MaterialStatusChoices` | Pilihan `TextChoices` untuk status kesiapan material elemen (`Pending`, `Ordered`, `On-Site`, `Ready for Install`). |

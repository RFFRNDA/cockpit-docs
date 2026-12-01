# Attributes (ShipElement)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_cost](actual_cost.md) | - | Biaya aktual yang telah dikeluarkan pada elemen. |
| [actual_end_date](actual_end_date.md) | - | Tanggal aktual pekerjaan elemen dinyatakan selesai. |
| [actual_start_date](actual_start_date.md) | - | Tanggal aktual dimulainya pengerjaan elemen. |
| [budgeted_cost](budgeted_cost.md) | - | Anggaran biaya yang dialokasikan untuk elemen. |
| [category](category.md) | - | FK opsional ke `Category` yang menentukan tahapan lifecycle bawaan elemen. |
| [component_name](component_name.md) | - | Nama komponen atau elemen spesifik kapal. |
| [critical_path](critical_path.md) | - | Penanda boolean apakah keterlambatan elemen ini menunda pengiriman akhir. |
| [health_status](health_status.md) | - | Status kesehatan jadwal/risiko elemen berdasarkan `HealthStatusChoices` dengan bawaan `GREEN`. |
| [latest_completed_stage](latest_completed_stage.md) | - | Properti yang mengembalikan nama tahap `Completed` terakhir, atau 'Pre-Implementation' bila belum ada. |
| [lead_engineer](lead_engineer.md) | - | FK opsional ke akun pengguna `lead_engineer` penanggung jawab elemen. |
| [material_status](material_status.md) | - | Status kesiapan material elemen berdasarkan `MaterialStatusChoices` dengan bawaan `PENDING`. |
| [plan_end_date](plan_end_date.md) | - | Tanggal target penyelesaian dasar (`baseline`) elemen. |
| [plan_start_date](plan_start_date.md) | - | Tanggal mulai dasar (`baseline`) elemen. |
| [progress](progress.md) | - | Persentase penyelesaian fisik elemen (0 sampai 100). |
| [quality_clear](quality_clear.md) | - | Penanda boolean apakah komponen telah lolos inspeksi QC. |
| [task_id](task_id.md) | - | Kode identifikasi unik elemen (bawaan UUID bila tidak diisi), misalnya 'STR-HUL-001'. |
| [weightage](weightage.md) | - | Bobot kontribusi elemen dalam persen terhadap penyelesaian total proyek. |

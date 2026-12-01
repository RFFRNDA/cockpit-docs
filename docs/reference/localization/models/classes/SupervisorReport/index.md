# SupervisorReport

Model laporan ringkasan eksekutif AI lintas proyek untuk suatu rentang tanggal pada modul Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class SupervisorReport
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan laporan supervisor yang diisi otomatis saat dibuat. |
| [end_date](attributes/end_date.md) | Tanggal akhir cakupan periode analisis laporan. |
| [executive_summary](attributes/executive_summary.md) | Ringkasan teks eksekutif lintas proyek hasil analisis AI. |
| [period](attributes/period.md) | Jenis periode laporan (misalnya 'weekly', 'monthly', atau 'custom') dengan bawaan 'weekly'. |
| [project_summaries_data](attributes/project_summaries_data.md) | Data JSON terstruktur berisi daftar ringkasan status per proyek. |
| [start_date](attributes/start_date.md) | Tanggal awal cakupan periode analisis laporan. |
| [strategic_recommendations_data](attributes/strategic_recommendations_data.md) | Data JSON terstruktur berisi daftar rekomendasi tindakan strategis korporat. |

# ProjectAiReport

Model penyimpanan hasil laporan analisis AI per proyek di aplikasi Localization.

## Definition

- **Type:** Class
- **Namespace:** `localization.models`
- **Bases:** `models.Model`

```python
class ProjectAiReport
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Waktu pembuatan laporan AI yang diisi otomatis saat disimpan. |
| [insights_data](attributes/insights_data.md) | Data JSON terstruktur berupa daftar wawasan strategis. |
| [model_name](attributes/model_name.md) | Nama model AI yang digunakan untuk menghasilkan laporan. |
| [project](attributes/project.md) | FK ke `Project` yang dianalisis. |
| [provider](attributes/provider.md) | Nama penyedia layanan LLM yang menghasilkan laporan. |
| [status_summary](attributes/status_summary.md) | Ringkasan teks status proyek hasil analisis AI. |
| [warnings_data](attributes/warnings_data.md) | Data JSON terstruktur berupa daftar peringatan dan item risiko. |

# ProjectAiReport

Subclasses ai_core.AiReportBase directly (brand new table, no migration risk) -- same pattern as marketing.ProjectAiReport.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `AiReportBase`

```python
class ProjectAiReport
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [insights_data](attributes/insights_data.md) | Data JSON terstruktur berupa daftar wawasan strategis hasil analisis AI. |
| [project](attributes/project.md) | FK ke `Project` yang dianalisis dalam laporan AI ini. |
| [warnings_data](attributes/warnings_data.md) | Data JSON terstruktur berupa daftar peringatan dan risiko proyek. |

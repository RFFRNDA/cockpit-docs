# ProjectAiReport

First app to subclass ai_core.AiReportBase (abstract) directly -- unlike localization.ProjectAiReport, which was kept standalone to avoid touching an existing table (see AI_AGENT_TARGET_ARCHITECTURE.md §5a), this is a brand new table so there's no migration risk. `payload` from the abstract base is left unused here in favor of the explicit warnings_data/insights_data columns, to keep the same query/admin ergonomics as localization.ProjectAiReport (e.g. filtering/searching a real JSONField column by name rather than reaching into a generic blob).

## Definition

- **Type:** Class
- **Namespace:** `marketing.models`
- **Bases:** `AiReportBase`

```python
class ProjectAiReport
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [insights_data](attributes/insights_data.md) | Daftar insight strategis terstruktur dalam format JSON. |
| [project](attributes/project.md) | Relasi ForeignKey ke Project yang dianalisis oleh laporan AI. |
| [warnings_data](attributes/warnings_data.md) | Daftar peringatan dan risiko terstruktur dalam format JSON. |

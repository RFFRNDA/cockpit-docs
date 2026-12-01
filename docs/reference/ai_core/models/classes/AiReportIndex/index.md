# AiReportIndex

Denormalized, cross-app read-model for AI agent activity.

## Definition

- **Type:** Class
- **Namespace:** `ai_core.models`
- **Bases:** `models.Model`

```python
class AiReportIndex
```

## Remarks

Written automatically by `BaseAppAiAgent.run()` alongside every report
created through the shared agent base, so a future cross-app dashboard
("all AI activity this week across every app") can query one table
instead of UNION-ing every app's own report table.
`report_id` is intentionally NOT a real ForeignKey -- the target model
differs per app (localization.ProjectAiReport, risk_engine.RiskAiReport,
...), so a GenericForeignKey would be the only FK-based alternative, at
the cost of DB-level cascade/integrity guarantees. This index is a
read-model, not the source of truth, so that trade-off doesn't apply
here (full discussion in AI_AGENT_TARGET_ARCHITECTURE.md §1c).

One row per report: (app_label, report_type, report_id) is unique, so
indexing the same report again updates its row instead of counting the
report twice. That holds as long as one (app_label, report_type) pair is
written by one agent with one report table; `AGENT_REGISTRY` is keyed by
app_label, which keeps it so today.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [app_label](attributes/app_label.md) | Label aplikasi Django asal laporan AI yang diindeks. |
| [created_at](attributes/created_at.md) | Waktu pembuatan laporan AI pada model asalnya yang diindeks. |
| [model_name](attributes/model_name.md) | Nama model LLM yang menghasilkan laporan terindeks. |
| [provider](attributes/provider.md) | Nama penyedia layanan LLM yang menghasilkan laporan terindeks. |
| [report_id](attributes/report_id.md) | Primary key laporan pada tabel model laporan masing-masing aplikasi. |
| [report_type](attributes/report_type.md) | Jenis laporan AI dengan nilai bawaan 'analysis'. |
| [status_summary](attributes/status_summary.md) | Ringkasan teks status dari laporan AI yang diindeks. |
| [target_repr](attributes/target_repr.md) | Representasi teks objek target yang dianalisis oleh laporan AI. |

## Methods

| Method | Description |
| :--- | :--- |
| [drop_rows_of_deleted_reports](methods/drop_rows_of_deleted_reports.md) | Delete the rows of `agent` whose report is gone, and return how many. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata AiReportIndex untuk pengurutan, index (app_label, report_type), serta constraint unik (app_label, report_type, report_id). |

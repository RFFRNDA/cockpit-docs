# AiReportBase

Abstract base for per-app AI report models.

## Definition

- **Type:** Class
- **Namespace:** `ai_core.models`
- **Bases:** `models.Model`

```python
class AiReportBase
```

## Remarks

Deliberately **abstract** (not a concrete model) so that an app's own
report model (e.g. `localization.ProjectAiReport`) subclassing this does
NOT trigger Django multi-table inheritance. Abstract inheritance copies
these fields into the child's own table as if they'd been pasted in by
hand -- no hidden parent table, no OneToOne PK, no migration surprise for
apps that already have a report table (see
AI_AGENT_TARGET_ARCHITECTURE.md §5a for the full reasoning).

New apps (marketing, pinishi, account_payable, risk_engine, ...) should
subclass this directly for their own concrete `*AiReport` model instead
of redefining these fields.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [created_at](attributes/created_at.md) | Timestamp otomatis saat baris laporan AI dibuat. |
| [model_name](attributes/model_name.md) | Nama model LLM yang digunakan untuk menghasilkan laporan AI. |
| [payload](attributes/payload.md) | Data JSON lengkap respons terstruktur dari LLM untuk laporan ini. |
| [provider](attributes/provider.md) | Nama penyedia layanan LLM yang memproses laporan AI. |
| [status_summary](attributes/status_summary.md) | Ringkasan teks status singkat dari hasil laporan AI. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi metadata model abstrak AiReportBase dengan urutan bawaan terbaru lebih dulu berdasarkan created_at. |

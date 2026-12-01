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
| [created_at](attributes/created_at.md) | - |
| [model_name](attributes/model_name.md) | - |
| [payload](attributes/payload.md) | - |
| [provider](attributes/provider.md) | - |
| [status_summary](attributes/status_summary.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# WorkflowTransition

Model aturan transisi berarah dari satu `WorkflowNode` ke node tujuan dalam satu template workflow.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowTransition
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [auto_transition](attributes/auto_transition.md) | BooleanField penanda apakah transisi dapat dijalankan secara otomatis (default `False`). |
| [from_node](attributes/from_node.md) | ForeignKey (`CASCADE`) ke `WorkflowNode` asal transisi. |
| [is_active](attributes/is_active.md) | BooleanField penanda apakah jalur transisi ini aktif (default `True`). |
| [requires_approval](attributes/requires_approval.md) | BooleanField penanda apakah transisi memerlukan persetujuan terlebih dahulu (default `False`). |
| [to_node](attributes/to_node.md) | ForeignKey (`CASCADE`) ke `WorkflowNode` tujuan transisi. |
| [transition_name](attributes/transition_name.md) | CharField opsional nama label transisi. |
| [workflow](attributes/workflow.md) | ForeignKey (`CASCADE`) ke `WorkflowTemplate` pemilik aturan transisi ini. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada pasangan `from_node` dan `to_node`. |

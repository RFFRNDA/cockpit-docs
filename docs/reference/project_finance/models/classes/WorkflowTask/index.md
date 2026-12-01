# WorkflowTask

One node of one item's workflow. It is done when ``actual_finish`` is set.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowTask
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_finish](attributes/actual_finish.md) | DateField opsional tanggal selesainya tugas node secara aktual. |
| [actual_start](attributes/actual_start.md) | DateField opsional tanggal mulainya tugas node secara aktual. |
| [instance](attributes/instance.md) | ForeignKey (`CASCADE`) ke `WorkflowInstance` pemilik tugas ini. |
| [node](attributes/node.md) | ForeignKey (`PROTECT`) ke `WorkflowNode` yang dijalankan pada tugas ini. |
| [planned_finish](attributes/planned_finish.md) | DateField opsional tanggal target selesai rencana tugas node. |
| [planned_start](attributes/planned_start.md) | DateField opsional tanggal mulai rencana tugas node. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi `unique_together` pada pasangan `instance` dan `node` serta urutan default berdasarkan `node__sequence`. |

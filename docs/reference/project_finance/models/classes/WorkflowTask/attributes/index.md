# Attributes (WorkflowTask)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [actual_finish](actual_finish.md) | - | DateField opsional tanggal selesainya tugas node secara aktual. |
| [actual_start](actual_start.md) | - | DateField opsional tanggal mulainya tugas node secara aktual. |
| [instance](instance.md) | - | ForeignKey (`CASCADE`) ke `WorkflowInstance` pemilik tugas ini. |
| [node](node.md) | - | ForeignKey (`PROTECT`) ke `WorkflowNode` yang dijalankan pada tugas ini. |
| [planned_finish](planned_finish.md) | - | DateField opsional tanggal target selesai rencana tugas node. |
| [planned_start](planned_start.md) | - | DateField opsional tanggal mulai rencana tugas node. |

# Attributes (WorkflowInstance)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [cost_item](cost_item.md) | - | OneToOneField (`CASCADE`) ke `CostItem` yang menjalankan alur workflow ini. |
| [started_at](started_at.md) | - | DateTimeField (`auto_now_add=True`) waktu dimulainya instance workflow. |
| [workflow](workflow.md) | - | ForeignKey (`PROTECT`) ke `WorkflowTemplate` yang diacu instance ini. |

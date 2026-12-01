# Attributes (WorkflowTransition)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [auto_transition](auto_transition.md) | - | BooleanField penanda apakah transisi dapat dijalankan secara otomatis (default `False`). |
| [from_node](from_node.md) | - | ForeignKey (`CASCADE`) ke `WorkflowNode` asal transisi. |
| [is_active](is_active.md) | - | BooleanField penanda apakah jalur transisi ini aktif (default `True`). |
| [requires_approval](requires_approval.md) | - | BooleanField penanda apakah transisi memerlukan persetujuan terlebih dahulu (default `False`). |
| [to_node](to_node.md) | - | ForeignKey (`CASCADE`) ke `WorkflowNode` tujuan transisi. |
| [transition_name](transition_name.md) | - | CharField opsional nama label transisi. |
| [workflow](workflow.md) | - | ForeignKey (`CASCADE`) ke `WorkflowTemplate` pemilik aturan transisi ini. |

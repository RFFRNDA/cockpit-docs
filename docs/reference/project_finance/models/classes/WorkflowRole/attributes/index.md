# Attributes (WorkflowRole)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [is_required](is_required.md) | - | BooleanField penanda apakah peran ini wajib menyelesaikan node (default `True`). |
| [node](node.md) | - | ForeignKey (`CASCADE`) ke `WorkflowNode` tempat peran ditugaskan. |
| [role](role.md) | - | CharField nama atau kode peran yang terkait pada node workflow. |

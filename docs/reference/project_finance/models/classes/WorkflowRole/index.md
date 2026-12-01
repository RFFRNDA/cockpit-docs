# WorkflowRole

Model peran yang terkait dan bersifat wajib pada satu `WorkflowNode`.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowRole
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [is_required](attributes/is_required.md) | BooleanField penanda apakah peran ini wajib menyelesaikan node (default `True`). |
| [node](attributes/node.md) | ForeignKey (`CASCADE`) ke `WorkflowNode` tempat peran ditugaskan. |
| [role](attributes/role.md) | CharField nama atau kode peran yang terkait pada node workflow. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint pada pasangan `node` dan `role`. |

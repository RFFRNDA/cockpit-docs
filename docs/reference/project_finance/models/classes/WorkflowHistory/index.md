# WorkflowHistory

Model log riwayat perpindahan node workflow yang terjadi pada satu `WorkflowInstance`.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class WorkflowHistory
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [action](attributes/action.md) | CharField deskripsi aksi perpindahan node workflow yang dicatat. |
| [created_at](attributes/created_at.md) | DateTimeField (`auto_now_add=True`) waktu terjadinya perpindahan. |
| [from_node](attributes/from_node.md) | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` asal sebelum perpindahan. |
| [instance](attributes/instance.md) | ForeignKey (`CASCADE`) ke `WorkflowInstance` pemilik riwayat ini. |
| [performed_by](attributes/performed_by.md) | ForeignKey opsional (`SET_NULL`) ke model user pelaksana perpindahan workflow. |
| [remarks](attributes/remarks.md) | TextField opsional keterangan tambahan riwayat perpindahan. |
| [to_node](attributes/to_node.md) | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` tujuan setelah perpindahan. |

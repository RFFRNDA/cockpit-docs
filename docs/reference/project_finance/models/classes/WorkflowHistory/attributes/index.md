# Attributes (WorkflowHistory)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [action](action.md) | - | CharField deskripsi aksi perpindahan node workflow yang dicatat. |
| [created_at](created_at.md) | - | DateTimeField (`auto_now_add=True`) waktu terjadinya perpindahan. |
| [from_node](from_node.md) | - | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` asal sebelum perpindahan. |
| [instance](instance.md) | - | ForeignKey (`CASCADE`) ke `WorkflowInstance` pemilik riwayat ini. |
| [performed_by](performed_by.md) | - | ForeignKey opsional (`SET_NULL`) ke model user pelaksana perpindahan workflow. |
| [remarks](remarks.md) | - | TextField opsional keterangan tambahan riwayat perpindahan. |
| [to_node](to_node.md) | - | ForeignKey opsional (`SET_NULL`) ke `WorkflowNode` tujuan setelah perpindahan. |

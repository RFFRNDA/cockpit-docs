# Attributes (BODNote)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [cost_item](cost_item.md) | - | ForeignKey (`CASCADE`) ke `CostItem` yang diberi catatan BOD. |
| [created_at](created_at.md) | - | DateTimeField (`auto_now_add=True`) waktu dibuatnya catatan BOD. |
| [creator](creator.md) | - | CharField nama pembuat catatan BOD. |
| [note](note.md) | - | TextField isi catatan BOD. |
| [updated_at](updated_at.md) | - | DateTimeField (`auto_now=True`) waktu pembaruan terakhir catatan BOD. |

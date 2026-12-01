# BODNote

Model catatan BOD (legacy) yang tertaut pada satu baris `CostItem`.

## Definition

- **Type:** Class
- **Namespace:** `project_finance.models`
- **Bases:** `models.Model`

```python
class BODNote
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [cost_item](attributes/cost_item.md) | ForeignKey (`CASCADE`) ke `CostItem` yang diberi catatan BOD. |
| [created_at](attributes/created_at.md) | DateTimeField (`auto_now_add=True`) waktu dibuatnya catatan BOD. |
| [creator](attributes/creator.md) | CharField nama pembuat catatan BOD. |
| [note](attributes/note.md) | TextField isi catatan BOD. |
| [updated_at](attributes/updated_at.md) | DateTimeField (`auto_now=True`) waktu pembaruan terakhir catatan BOD. |

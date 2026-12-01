# TaskCreateView

CreateView dengan TaskEvidenceMixin untuk menambahkan Task baru beserta berkas bukti.

## Definition

- **Type:** Class
- **Namespace:** `agile.views`
- **Bases:** `TaskEvidenceMixin`, `BaseAgileCreateView`

```python
class TaskCreateView
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [form_class](attributes/form_class.md) | Kelas form TaskCreateForm yang mengecualikan field is_completed saat pembuatan. |
| [model](attributes/model.md) | Model Task yang dibuat oleh view ini. |

# Project

One ERP project an invoice line is booked to. Its own thin dictionary, as `account_payable.Project`.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class Project
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [code](attributes/code.md) | CharField opsional kode proyek dari ERP. |
| [name](attributes/name.md) | CharField opsional nama proyek dari ERP. |
| [objects](attributes/objects.md) | Manager default `Project` berbasis `GuardedQuerySet`. |
| [project_id](attributes/project_id.md) | IntegerField unik ID proyek di ERP. |

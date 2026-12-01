# Customer

One ERP commercial partner: a company with all its contacts, as ERP puts it on the receivable lines.

## Definition

- **Type:** Class
- **Namespace:** `account_receivable.models`
- **Bases:** `models.Model`

```python
class Customer
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [name](attributes/name.md) | CharField opsional nama mitra komersial pelanggan dari ERP. |
| [objects](attributes/objects.md) | Manager default `Customer` berbasis `GuardedQuerySet`. |
| [partner_id](attributes/partner_id.md) | IntegerField unik ID mitra komersial (`res_partner`) di ERP. |

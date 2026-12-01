# LeadTimeArrival

One work group the ERP saw arrive: a row its class's `LeadTime` is taken over, with who sold it and from where.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.Model`

```python
class LeadTimeArrival
```

## Remarks

Rewritten with `LeadTime` on every ETL run, so a page's material detail always adds up to the class figure.
Vendor, country and incoterm come from the PO the work group names; they stay empty when that PO is not found.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [country](attributes/country.md) | - |
| [days](attributes/days.md) | - |
| [erp_id](attributes/erp_id.md) | - |
| [incoterm](attributes/incoterm.md) | - |
| [lead_class](attributes/lead_class.md) | - |
| [name](attributes/name.md) | - |
| [objects](attributes/objects.md) | - |
| [project_code](attributes/project_code.md) | - |
| [swbs_group](attributes/swbs_group.md) | - |
| [vendor](attributes/vendor.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# LeadClass

How long a kind of material takes from PO to arrival at PAL.

## Definition

- **Type:** Class
- **Namespace:** `scm.models`
- **Bases:** `models.TextChoices`

```python
class LeadClass
```

## Remarks

Three, because the ERP's own plans for the yards' running ships (Material
Progress, `plan_used_date - plan_po`) cluster that way: bulk and outfitting
up to 351 days, equipment up to 591, propulsion and weapons beyond.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [BULK](attributes/BULK.md) | - |
| [EQUIPMENT](attributes/EQUIPMENT.md) | - |
| [MAJOR](attributes/MAJOR.md) | - |

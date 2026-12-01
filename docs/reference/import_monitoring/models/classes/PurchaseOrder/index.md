# PurchaseOrder

Purchase Order Monitoring Model (Module 2).

## Definition

- **Type:** Class
- **Namespace:** `import_monitoring.models`
- **Bases:** `models.Model`

```python
class PurchaseOrder
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [incoterm](attributes/incoterm.md) | - |
| [INCOTERM_CHOICES](attributes/INCOTERM_CHOICES.md) | - |
| [material](attributes/material.md) | - |
| [po](attributes/po.md) | - |
| [priority](attributes/priority.md) | - |
| [PRIORITY_CHOICES](attributes/PRIORITY_CHOICES.md) | - |
| [qty](attributes/qty.md) | - |
| [stage](attributes/stage.md) | Name of the stage the PO is at. |
| [stage_index](attributes/stage_index.md) | - |
| [supplier](attributes/supplier.md) | - |
| [vessel](attributes/vessel.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [calculate_status](methods/calculate_status.md) | The logistics status, read from the schedules each time (planned vs actual dates); it is not stored. If any stage has actual_date > planned_date, or is overdue (planned_date < today without actual_date), it is 'Delayed'. If any pending stage has planned_date == today, it is 'Potentially Delayed'. Otherwise, it is 'On Time'. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

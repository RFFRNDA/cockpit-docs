# MaterialNeed

One material of an IPP line's material take-off (MTO), against what has been ordered and received for it.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.models`
- **Bases:** `models.Model`

```python
class MaterialNeed
```

## Remarks

Not a copy of an ERP table, which this repo does not keep: the ERP holds the
need (MTO), the request (PR), the order (PO), and the receipt apart, joined only
by foreign keys, and has this line in no table of its own. The ETL builds it from that
chain (`budget_cash/materials.py`) and replaces a project's whole set on every
run, as it does `ControlAccountMonth`. Lateness, price per ton, and the
forecast are not stored: they depend on the day the page is read.

Quantities are in the unit the PO lines use, which the MTO holds as its second
unit. Weight is kept only when the MTO counts the material in kg.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [advice](attributes/advice.md) | - |
| [control_account](attributes/control_account.md) | - |
| [days_late](attributes/days_late.md) | - |
| [days_past_due](attributes/days_past_due.md) | - |
| [due_on](attributes/due_on.md) | - |
| [erp_mto_line_id](attributes/erp_mto_line_id.md) | - |
| [last_ordered_on](attributes/last_ordered_on.md) | - |
| [last_received_on](attributes/last_received_on.md) | - |
| [missing_kg](attributes/missing_kg.md) | - |
| [name](attributes/name.md) | - |
| [needed_on](attributes/needed_on.md) | - |
| [objects](attributes/objects.md) | - |
| [order_by](attributes/order_by.md) | - |
| [ordered_idr](attributes/ordered_idr.md) | - |
| [ordered_qty](attributes/ordered_qty.md) | - |
| [other_unit_lines](attributes/other_unit_lines.md) | - |
| [over](attributes/over.md) | - |
| [overdue](attributes/overdue.md) | Past `due_on` with some of it not yet received; False until `materials.MaterialPicture` has dated it. |
| [planned_kg](attributes/planned_kg.md) | - |
| [planned_price](attributes/planned_price.md) | - |
| [planned_qty](attributes/planned_qty.md) | - |
| [planned_t](attributes/planned_t.md) | - |
| [priced_qty](attributes/priced_qty.md) | - |
| [procurement_stage](attributes/procurement_stage.md) | - |
| [received_qty](attributes/received_qty.md) | - |
| [short_qty](attributes/short_qty.md) | - |
| [unit](attributes/unit.md) | - |
| [unit_price](attributes/unit_price.md) | Rupiah per purchase unit: what its PO lines paid, else the MTO's own price; None when neither has one. |
| [unreceived_qty](attributes/unreceived_qty.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [kg](methods/kg.md) | `quantity` in the purchase unit as kg, by this line's own weight per unit; None without a weight. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

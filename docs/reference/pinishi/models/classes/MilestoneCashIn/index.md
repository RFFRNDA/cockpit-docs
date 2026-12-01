# MilestoneCashIn

Cash-in plan and actual of one milestone, typed in on the Milestones tab.

## Definition

- **Type:** Class
- **Namespace:** `pinishi.models`
- **Bases:** `models.Model`

```python
class MilestoneCashIn
```

## Remarks

A table of its own, 1:1 with the milestone, not columns on `TaskRegister`:
most schedule rows are not milestones and carry no money. Typed by hand
until the termin data kept in IM4 / Cash In is linked; the tab reads only
this table, so that link can replace the typing without touching the page.
Totals are summed per currency, never across.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [actual_amount](attributes/actual_amount.md) | - |
| [Currency](attributes/Currency.md) | - |
| [currency](attributes/currency_2.md) | - |
| [milestone](attributes/milestone.md) | - |
| [plan_amount](attributes/plan_amount.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [clean](methods/clean.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

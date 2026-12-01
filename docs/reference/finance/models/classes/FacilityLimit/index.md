# FacilityLimit

What Treasury wrote down about `facility` from `date`, in the currency of the facility: the most the company may draw (`amount`) and the rule for when a used part of it comes back (`restoration`).

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `models.Model`

```python
class FacilityLimit
```

## Remarks

A row is never changed. A correction and a new limit are each another row for the same facility, and the limit on a
date is the newest row dated on or before it (`standing_in`): the latest date, and on that date the highest id. The
rows are the log. A limit stands until another row replaces it, as an `OpeningBalance` does. A limit is not cash on
hand, so it is not an `OpeningBalance` and never enters the company's cash total.

What is used of a limit and what remains of it are not written here: they are worked out from the lists the bank sent
and the rule of the row in force (`account_payable.services.facility_usage`).
`restoration` is dated like the limit: a past day is read with the rule written for it. Empty means the rule is not
known, which is allowed and is shown as such.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [date](attributes/date.md) | - |
| [entered_at](attributes/entered_at.md) | - |
| [entered_by](attributes/entered_by.md) | - |
| [facility](attributes/facility.md) | - |
| [Restoration](attributes/Restoration.md) | - |
| [restoration](attributes/restoration_2.md) | - |
| [writer](attributes/writer.md) | Who wrote it, as a name; empty once that account is gone. |

## Methods

| Method | Description |
| :--- | :--- |
| [by_currency](methods/by_currency.md) | What the credit lines hold on `day`, one entry per currency of the facilities with IDR first and then by symbol: the currency, the sum of the limits (`limit`) and the rows in force (`lines`) by facility name. |
| [standing_in](methods/standing_in.md) | `{facility id: row}` of the limits in force on `day`, from `rows` (newest first). |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

# ObligoLine

One row of an Obligo list: the BTD, and the vendor and the day it falls due when whoever pasted it knows them.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ObligoLine
```

## Remarks

Whoever knows which BTDs are on the list is not always who knows the vendor or the due date, so the BTD is the only
cell a line must have and `gaps` says which of the others is still empty. The same BTD twice in one list is
allowed: finding that is what the list is read for. Rows keep the order they were pasted in (`pk`).

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [btd](attributes/btd.md) | - |
| [disbursed_days](attributes/disbursed_days.md) | Days from the disbursement to today, or None while the line has none. Counted when asked, never stored. |
| [disbursed_on](attributes/disbursed_on.md) | - |
| [due_date](attributes/due_date.md) | - |
| [GAP_CELLS](attributes/GAP_CELLS.md) | - |
| [GAP_EXCUSED_BY](attributes/GAP_EXCUSED_BY.md) | - |
| [gaps](attributes/gaps.md) | The `GAP_CELLS` the line leaves empty, in their order. Read off the line itself and stored nowhere, so filling a cell in is all it takes for the line to be complete. |
| [obligo_list](attributes/obligo_list.md) | - |
| [vendor](attributes/vendor.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

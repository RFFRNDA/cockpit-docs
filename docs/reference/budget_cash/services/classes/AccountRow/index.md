# AccountRow

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class AccountRow(account: ControlAccount, committed: Decimal, actual: Decimal, cb: Decimal | None = None, headroom: Decimal | None = None, eac: Decimal | None = None, materials: object = None)
```

## Attributes

| Attribute | Description |
| :--- | :--- |
| [account](attributes/account.md) | - |
| [actual](attributes/actual.md) | - |
| [cb](attributes/cb.md) | - |
| [committed](attributes/committed.md) | - |
| [eac](attributes/eac.md) | - |
| [etc](attributes/etc.md) | Cost to end: what the line is still expected to cost, on top of what was billed. |
| [forecast](attributes/forecast.md) | - |
| [forecast_over](attributes/forecast_over.md) | - |
| [headroom](attributes/headroom.md) | - |
| [materials](attributes/materials.md) | - |
| [overcommitted](attributes/overcommitted.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [etc_by_month](methods/etc_by_month.md) | `etc` spread evenly over the months its WBS node is scheduled, from this month on; None holds the unscheduled. |

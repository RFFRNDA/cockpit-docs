# PlanColumn

One column of the monthly material plan: the months from `first` to `last`, or the undated.

## Definition

- **Type:** Class
- **Namespace:** `budget_cash.services`

```python
class PlanColumn(label: str = '', first: date | None = None, last: date | None = None, undated: bool = False, total: bool = False, title: str = '')
```

## Remarks

A month column has one month at both ends and no label, so the page writes the month.
An open end reaches every month on that side.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [first](attributes/first.md) | - |
| [label](attributes/label.md) | - |
| [last](attributes/last.md) | - |
| [title](attributes/title.md) | - |
| [total](attributes/total.md) | - |
| [undated](attributes/undated.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [amount](methods/amount.md) | What `spread` (`{month: rupiah}`, None for the undated) holds in this column; None when nothing. |

# FundSource

A pot of money Treasury names and counts every day (`Kas BNI`, a project's account, `Sisa Bidding`).

## Definition

- **Type:** Class
- **Namespace:** `finance.models`
- **Bases:** `CaseInsensitiveName`, `models.Model`

```python
class FundSource
```

## Remarks

Only the name is stored here. What the pot holds on a day is an `OpeningBalance` row that points at it. The name is
how Treasury types and pastes a source, so two names that differ only by case or spacing are one source
(`fundsource_name_unique_ci`), and renaming one is a change of this row, not of every balance written for it.

It is not ERP's `account.fund.source`, a fund born from a receipt: whether the two lists are the same is not
known, and the link, once it is, is a column here.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [name](attributes/name.md) | CharField nama sumber dana kas yang dikelola Treasury. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi unique constraint case-insensitive pada `Lower('name')`. |

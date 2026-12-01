# paper_dates

`[(paper key, label, date or None)]` for every paper of `CollectionPaper.PAPERS`, in that order.

## Definition

- **Type:** Attribute
- **Namespace:** `account_receivable.models`
- **Class:** `Collection`

## Remarks

Reads through `.all()`, so a prefetch of `papers` serves a list. A row not saved yet has none.

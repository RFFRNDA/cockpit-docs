# with_group_keys

Annotate what the AP list groups by: `payment_kind` (`with_payment_kind`), `kind_rank` (its place in`PAYMENT_KINDS`, so the groups come as a list names them) and `project_group` (the codes of the AP's projects, joined in the order the database gives them, NULL for an AP without one so that it comes last).

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_group_keys()
```

## Remarks

`project_group` only brings the APs of one set of projects together in the order of the list. The heading of
the group is written from the AP's projects as its cell writes them (`project_labels`), not read from this
column; the two tell the same groups apart, since two APs have the same text exactly when they hold the same
projects.

Three columns of the one query that orders the list. The page's rows need only `payment_kind` for their heading
rows (`with_payment_kind`): no query of its own per row. `kind_rank` is a second `CASE` over the same `EXISTS`
as `payment_kind`: the database does not share them, so a list ordered by kind evaluates them twice per AP.

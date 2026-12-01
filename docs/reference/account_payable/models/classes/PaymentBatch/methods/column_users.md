# column_users

`[(user, tier or None), ...]` for the matrix columns, `tier` being `rbac.tier(user)`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def column_users(given=None, departed=None, here=None, review_holders=None)
```

## Remarks

`given`, `departed`, `here` and `review_holders` are what the reads below return (`seating.read` for `here`,`holders(rbac.REVIEW, wildcard=False)` for `review_holders`). A caller listing
many batches reads them once for all of them and passes them in; `given` is then everyone who holds the
right, of whom this batch keeps those that belong to it (`seated`), and `departed` lists, by username, the
people who decided here and are not among them, and those whose cells are review answers (`review_stage_ids`)
even when they answered no line.

People who were given the right to decide, in the order of `ApprovalSeat`, a person whose roles have no
place after them, and then by the names of their roles (alphabetical, as a label does; nothing here compares
what a role is called). What a person may do besides deciding (`tier`) does not move the column: the Kadiv
Treasury also proposes and stands where its seat says. Whoever finalizes comes
last, because that column is the decision. People who decided here but are no longer given it
stay visible before the last group (tier None when they hold no
approval scope at all). A person who holds the right only through the
wildcard is one of those: a column once they decide, not before. Whoever
only proposes (Treasury) is the same: a batch submitted before Treasury
stopped deciding keeps its column. So does a demo person in a real batch.

A proposal under review (`status` 'reviewing') has the columns of the Treasury review (`review_columns`),
whatever each holds: a person may hold no scope of `APPROVAL` at all, so her tier can be None.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `given` | - | `None` |
| `departed` | - | `None` |
| `here` | - | `None` |
| `review_holders` | - | `None` |

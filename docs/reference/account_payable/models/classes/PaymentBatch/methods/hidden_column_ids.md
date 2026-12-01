# hidden_column_ids

Ids of the people whose column `viewer` may not read yet: whoever finalizes, until the columns ahead of hers have answered.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

```python
def hidden_column_ids(viewer, columns=None)
```

## Remarks

It opens when they all have (`deciders_done`), when the proposal is finalized, and for anyone who finalizes. The
rule of the readers that know who reads: the matrix, its PDF and workbook, the history, the line's answers panel,
the lines marked as disputed, and the AP Agent's team activity and line table. Those that do not (the feed,`agent_panel`'s moved-since list) are marked `DEBT:`. With no `viewer` nothing is open. `columns` is`column_users()` for a caller that has read it already: each call builds its users again, and so reads their
access again.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `viewer` | - | - |
| `columns` | - | `None` |

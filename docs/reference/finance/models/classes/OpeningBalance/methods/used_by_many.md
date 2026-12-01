# used_by_many

`{row.pk: what points at that row}`: one read per protecting relation, however many rows.

## Definition

- **Type:** Method
- **Namespace:** `finance.models`
- **Class:** `OpeningBalance`

```python
def used_by_many(rows)
```

## Remarks

A relation whose model names an `OWNER` field (a row that only joins a proposal to its balances) gives what
that field points at, since that is what a reader of the screens knows.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `rows` | - | - |

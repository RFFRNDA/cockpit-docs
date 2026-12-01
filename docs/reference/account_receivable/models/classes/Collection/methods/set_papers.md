# set_papers

Bring the papers to `dates`, `{paper key: date or None}`: a date writes its row, None deletes it.

## Definition

- **Type:** Method
- **Namespace:** `account_receivable.models`
- **Class:** `Collection`

```python
def set_papers(dates)
```

## Remarks

Row by row, never in bulk: `CollectionPaper` is in the audit log, whose signals a bulk write skips. The
lock on this row keeps two writers from both creating the same paper.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `dates` | - | - |

# wbs_gaps

The judgements an IPP line's WBS node cannot support yet, in the order the tab lists them.

## Definition

- **Type:** Function
- **Namespace:** `budget_cash.services`

```python
def wbs_gaps(node, one_date: bool, today: date) -> list[str]
```

## Remarks

Timing needs planned dates that differ between nodes; progress against spend needs a progress
figure; lateness needs an actual start once the planned start has passed (a node not yet due
to start owes none). A line without a node supports none of them.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `node` | - | - |
| `one_date` | `bool` | - |
| `today` | `date` | - |

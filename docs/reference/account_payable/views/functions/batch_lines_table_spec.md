# batch_lines_table_spec

The lines of a draft or a recorded proposal as a table, ten to a page, with the component's own numbered foot.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def batch_lines_table_spec(columns)
```

## Remarks

The rows are objects that `_matching_lines` has already narrowed by the search and the state filter, so no column
carries a filter. `columns` is what the component draws the head from. The approval matrix is no table of the
component (one column per person, the totals above the lines, a pane with a height and a scroll memory): it draws its
own rows in chunks.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `columns` | - | - |

# read_rows

`[(Excel row, {column: cell})]` of the non-blank rows below the header; None when the file cannot be used.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.table_import`

```python
def read_rows(fileobj, header, result, aliases=None, optional=())
```

## Remarks

Row numbers are the sheet's own (the header is row 1), which is what the reader of an error looks for. The
reason a file cannot be used goes into `result.errors`. Columns beyond `header` are ignored.
With `aliases` (another name a file may give a column, to the column's name in `header`) a name is matched ignoring
case. A column of `optional` may be missing from the file; its value is then None.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `fileobj` | - | - |
| `header` | - | - |
| `result` | - | - |
| `aliases` | - | `None` |
| `optional` | - | `()` |

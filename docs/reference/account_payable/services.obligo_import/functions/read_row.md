# read_row

The cells of one line (a mapping of `name`, `btd`, `due_date`, `disbursed_on` and `amount`, any of them missing) as `(Line, '')`, else `(None, why not)`. Only the BTD must be there: the name, the dates and the Tagihan are what whoever pasted may not know. A cell with no BTD number in it is kept as typed, for the readers of the list to see that no payment carries it.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.obligo_import`

```python
def read_row(cells)
```

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `cells` | - | - |

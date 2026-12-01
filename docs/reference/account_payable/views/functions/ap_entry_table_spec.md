# ap_entry_table_spec

The AP list as a table: its head, the filters of its panel and its page foot are all read from here.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def ap_entry_table_spec(*, choices, kind_counts=None, may_select=False, may_open=False, selectable_url='')
```

## Remarks

`choices` is `(currency symbols, instrument names)` the filters offer, `kind_counts` how many APs each kind chip
would show. The filters are spelled as the old search form spelled them (`q`, `status`, `currency`, `instrument`,`vendor`, and `kind` for the chips that were links), so a saved link still filters; `view` and the page number are
not filters and ride on every link. A link that names no status opens on Not paid; `status=` and `all` in a saved link are every status, and`cancelled` or `unrecognised` is the third pick (`status_scope`). A value of a saved link that matches nothing leaves no rows (see `Choice`).`selectable_url` is where the select-all box asks for the ids it picks.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `choices` | - | - |
| `kind_counts` | - | `None` |
| `may_select` | - | `False` |
| `may_open` | - | `False` |
| `selectable_url` | - | `''` |

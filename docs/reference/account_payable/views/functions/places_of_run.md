# places_of_run

The places the numbers of a logged import went, as the columns of the box and of the page of the import.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def places_of_run(run, leave_out=(), texts=None)
```

## Remarks

One place for each of the recorded proposal, the draft and the numbers not added, in that order; a place with
nothing in it is left out. Each is `{'kind', 'count', 'batch', 'numbers', 'more', 'all_numbers_text'}`, `kind` being
the outcome of its rows, `numbers` the first `PLACE_NUMBERS` of them in list order, `more` how many that leaves out
and `all_numbers_text` every one of them, one to a line, for the button that copies them: a proposal also has its `lines` and`total_idr`, which are what the column shows of it, and the numbers not added have their `errors` as`[(row, words)]`. A proposal discarded since has no column. `leave_out` are numbers not to count (the ones waiting
for ERP, which the page sends again by itself).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `run` | - | - |
| `leave_out` | - | `()` |
| `texts` | - | `None` |

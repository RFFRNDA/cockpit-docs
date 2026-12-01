# import_notes

What a logged import says of its numbers, read from its rows: the one place the words come from, so the page right after the import and the page of that import in the history say the same.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def import_notes(run, *, may_attend, leave_out=(), with_button=True)
```

## Remarks

`{'later': the numbers a later import added, 'left_out': the sentence naming the proposals that held payments (or ''), 'rows': {row pk: message}}` for each
number not added, the message without the number (the page prints it apart), and `'attention'`, the `(url, count)`
of the Needs attention page filtered to the numbers of the list that wait there now (and how many wait: the filter
holds fewer when they do not fit the box), or `None` when none do, the
reader does not open that page (`may_attend`) or `with_button` is off. `leave_out` are numbers not to tell (the ones waiting for ERP).

Read live: a payment the sync held may have been filed since, a number asked of ERP may have come in, and the
words say what is true now. A row that went to a proposal says nothing here.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `run` | - | - |
| `may_attend` | - | - |
| `leave_out` | - | `()` |
| `with_button` | - | `True` |

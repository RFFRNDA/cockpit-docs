# warm_default_list

Work out the list a person gets by opening it with no filter, so the first one to open it after the data changed does not wait for it.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def warm_default_list()
```

## Remarks

Called where the list was just forgotten and no person waits: by the sync, and by a file upload of LC/SKBDN. The
passes over every AP that `_explorer` makes for that request (the order, the counts beside the kind chips, and the
row of sums) are made now and kept under the same keys, because they are built by the same functions and the same day. A list with a
filter, a list read after `list_memory.TTL` or after midnight, and one read after a writer that only forgets is still
worked out when someone asks. It never raises: a list that is not warm is only slower, and what asked must not fail
(the test that reads the page after a warm is what shows a warm that fills nothing).

# among

The pks of the APs that are SCF, as a set: of `entry_ids` when named, of every AP when not. The filter by SCF reads it, so "not SCF" is every AP that is not in it, and with no Obligo list at all that is every AP.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.services.scf`

```python
def among(entry_ids=None)
```

## Remarks

Named, it is what `marks` says True of. Unnamed, it cannot go through `marks`, which reads the payments of the APs it is
given (all of them, on 60,000 payments), so it goes the other way: from the numbers the lines of the lists carry to the
payments whose Check No may hold one (`payments_carrying`, the reader the Obligo page's check uses), and keeps the APs
of those that really do. The two give the same set (`test_obligo` holds that). The answer is kept by `list_memory` under
the lines it was read from, and forgotten when a line or a payment is saved (a payment the sync purges forgets through the sync); a payment text typed after the sync waits `list_memory.TTL`.

DEBT: read cold it takes about 2 s on SQLite with 60,000 payments and 127 lines, and its cost on Postgres at prod size
(about the same count) is unmeasured; a Server-Timing reading of the AP list under `?scf=scf` on staging removes it, or
the trigram index noted in `payments_carrying` if it dominates.
DEBT: the dialog that adds APs to a proposal (`_batch_rows.html`) does not draw the mark; passing its rows through`annotate` and one line of its template removes it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `entry_ids` | - | `None` |

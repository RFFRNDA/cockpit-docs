# split_count

How many entries this source row was split into: its markers under the same table and id.

## Definition

- **Type:** Attribute
- **Namespace:** `finance.models`
- **Class:** `CashFlowEntrySource`

## Remarks

Counted, not stored (a stored copy went stale whenever one split was deleted). A rerun prunes
a split it no longer makes by its `split_index` (`CashFlowLoader.prune`), never by this count.

# ranked

Highest `APEntry.priority` first, ties to the newest `pk`: the order of the AP list, worked out in the database.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def ranked(today)
```

## Remarks

The arithmetic of `APEntry.weight`, `amount_idr_from` and `age_days`, written in SQL so that no AP is loaded to be
sorted: the database sorts and only the ids come back, which `list_memory` keeps. The IDR figure is the one`with_idr` works out. `RankedOrderTests` checks that the two orders agree.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |

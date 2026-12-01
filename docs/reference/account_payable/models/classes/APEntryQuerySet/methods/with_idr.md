# with_idr

Alias `idr_figure`, the amount in IDR at the rate of the day treasury received it (else `today`), and `idr_missing`, 1 for an AP whose currency has no rate.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_idr(today)
```

## Remarks

The one place the database works out the figure a list prints as "Amount (IDR)" (`APEntry.amount_idr_from` in
Python): the ranking orders by it and the sums under a table add it up, so the two cannot name different
rules. Rounded to cents per AP as `to_idr` does, but half away from zero where `to_idr` rounds half to even, so
a sum may stand a cent or so from the sum of what the rows print (the DEBT in `ranked`).
An AP with no amount has no figure and is not missing one (`idr_missing` is 0 for it); a table that adds up`idr_figure` without `idr_missing` says nothing of the APs that have no rate.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |

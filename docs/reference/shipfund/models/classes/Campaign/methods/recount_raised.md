# recount_raised

Lock this row, recount `dana_terkumpul` from the ledger, and save it.

## Definition

- **Type:** Method
- **Namespace:** `shipfund.models`
- **Class:** `Campaign`

```python
def recount_raised()
```

## Remarks

The definition: executed SETORAN minus executed PENGEMBALIAN on this
campaign's escrow account. Issuer funding (PENDANAAN) is not investor
money and does not count; neither do instructions the custodian has not
executed. The result is stored as it is, negative included, because a
negative total means the ledger refunded more than it took and hiding
it would hide that.

The one writer of the column: every money path and the seed call this,
and the row lock makes two custodian messages for one campaign recount
one after the other instead of both from the same old ledger.

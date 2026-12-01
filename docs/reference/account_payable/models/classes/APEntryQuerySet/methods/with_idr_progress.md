# with_idr_progress

Alias `idr_paid` and `idr_remaining`, what `with_payment_progress` calls `paid_amount` and `remaining_amount` in IDR, and `idr_paid_missing` and `idr_remaining_missing`, 1 for an AP with such an amount that has no rate.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_idr_progress()
```

## Remarks

Read after `with_idr` and `with_payment_progress`, which it needs: the same rate, on the same day, rounded as`idr_figure` is, so the three columns of a list stand in one rule. An amount of nothing needs no rate, and is not
missing one.

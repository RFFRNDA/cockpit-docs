# with_payment_status

Annotate `payment_status`: 'open', 'paid', 'cancelled' or 'unrecognised', for every row in one query.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def with_payment_status()
```

## Remarks

The conditions are disjoint, so their order does not matter; `APEntry._status` returns
the annotation when it is there.

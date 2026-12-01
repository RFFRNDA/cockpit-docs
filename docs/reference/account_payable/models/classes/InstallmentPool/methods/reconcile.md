# reconcile

Whether the tie `stored` now in the database is not the one the run last read or wrote for `payment`.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentPool`

```python
def reconcile(payment, stored)
```

## Remarks

Someone else tied it or let go of it meanwhile (treasury, by hand). That tie stays: `payment` takes it, the
pool records it (what the run took from it is free again, what treasury took is held), and the caller leaves
the tie it matched unwritten.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `payment` | - | - |
| `stored` | - | - |

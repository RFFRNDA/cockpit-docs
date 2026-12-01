# cover_surplus

Make each posted payment of this AP pay the free installments its surplus covers; returns how many it took.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def cover_surplus()
```

## Remarks

For a payment posted for more than the installment it is tied to: ERP paid two installments in one payment,
so there is nothing for Treasury to confirm. It reaches payments that were tied while still a draft (the
suggestion and the Tie list both offer a draft), and a re-issue of a payment that had covered some, which
the sync ties to the installment of the one it replaces and nothing else. Works on an AP of any status.

# derive_installments_of_paid

`derive_installments` for an AP that is paid, which that one refuses.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def derive_installments_of_paid()
```

## Remarks

The sync leaves a paid AP without a plan (`APEntryLoader._derive_installments`), so a payment first read
as posted has no installment, and a recorded payment proposal needs one per payment. Treasury's list names
those payments, so the importer asks for them here, per AP. Every live payment of a paid AP is posted, so
giving all of them an installment is giving the listed ones theirs.

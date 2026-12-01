# purge_unpayable

Take out of this AP the payments whose stored kind is one of `kinds` (no payable), and the ERP ids in `also` (payments the sync files again on their own, `notice` telling the reviewers who lose an answer why), and the AP when nothing else is on it; `Purged` says what went.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def purge_unpayable(kinds, also=(), notice=None)
```

## Remarks

The sync's way of making the ledger what its rules make of ERP. An AP that holds only such payments goes whole,
with the installments made for them; one that holds a payable too loses only them, and its amount is the sum of
what is left (`refresh_amount`). Their lines leave the proposals not submitted yet
(`PaymentBatchLine.take_out_unsubmitted`), and the reviewers are told of the answers they lose. Held, and left
as it is: a line of a submitted proposal or a payment Treasury recorded on an installment made for the payment,
an installment of Treasury's own plan on an AP that would be empty, and an AP added here (`is_imported`). One
row of the audit log says which AP went and what it held; no person did it, so its actor is empty.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `kinds` | - | - |
| `also` | - | `()` |
| `notice` | - | `None` |

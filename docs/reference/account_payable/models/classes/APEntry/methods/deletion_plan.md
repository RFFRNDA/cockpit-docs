# deletion_plan

What deleting this AP takes with it, read once as a `DeletionPlan` for the dialog, the delete and the log row.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def deletion_plan()
```

## Remarks

Its `token` follows the pattern of `PaymentBatch.stale_token`: a digest of the lines, the number of answers, the
manual payments and the installments, so the delete can tell that what the person was shown is what is there.

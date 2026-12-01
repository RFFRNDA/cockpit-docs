# rejected_batches

`{installment pk: batch pk}`: the latest finalized batch whose finalizer (CEO) rejected each one here.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def rejected_batches()
```

## Remarks

Kept whatever happened next: one approved in a later batch is both, and`approved_on_record` says which decision stands.

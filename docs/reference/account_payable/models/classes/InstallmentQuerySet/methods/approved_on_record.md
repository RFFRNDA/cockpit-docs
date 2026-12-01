# approved_on_record

Installments the finalizer (CEO) approved in a finalized batch, whether or not ERP took the payment back since.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `InstallmentQuerySet`

```python
def approved_on_record()
```

## Remarks

The decision as the batch recorded it. What counts today is `approved`; this is for a reader that asks what the
CEO decided, or that must still find an approval ERP has put on hold.

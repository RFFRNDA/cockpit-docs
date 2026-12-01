# deletion_refusal

`(code, message)` saying why this AP cannot be deleted by hand, or None when it can. Reads, takes no lock.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

```python
def deletion_refusal()
```

## Remarks

Two refusals and no other. The Delete level of `LC` covers the payables Treasury typed itself (`is_imported`,
the ones that carry an import row); an AP without one, made by the sync or by any other way, is outside that
scope (`not_imported`). An AP with ERP payments cannot go because `ErpPayment.entry` is PROTECT
(`has_erp_payments`), whatever the payment's state. Every other AP goes, with its lines in the proposals of any
stage and the manual payments on it.

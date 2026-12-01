# payment_batch_vendor_invoices

The invoices (APs) of one vendor of a proposal, paid or not: what opens under the vendor of a matrix line.

## Definition

- **Type:** Function
- **Namespace:** `account_payable.views`

```python
def payment_batch_vendor_invoices(request, pk, vendor_id)
```

## Remarks

Only a vendor that has a line in this proposal is answered, so the address cannot be used to list any vendor. The
ones not paid come first. Each carries what has gone out when only part of it has (`with_payment_progress`).

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `request` | - | - |
| `pk` | - | - |
| `vendor_id` | - | - |

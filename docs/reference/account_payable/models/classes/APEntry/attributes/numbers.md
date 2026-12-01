# numbers

ERP payment numbers, the original first; else the document number.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

From `with_payment_numbers` when the row came with it, else from `erp_payments.all()`, so a prefetch serves a page.

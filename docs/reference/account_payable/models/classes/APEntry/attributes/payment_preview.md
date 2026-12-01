# payment_preview

`PaymentPreview`: the first `PAYMENT_PREVIEW` ERP payments of this AP and how many it has.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

A page that loaded `with_payment_preview` reads the two it loaded; any other page reads
the prefetch of `erp_payments` and takes the first two from it.

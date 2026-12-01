# HeldErpPayment

An ERP payment the sync keeps out of the ledger until ERP or Treasury settles why; the attention page lists it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class HeldErpPayment
```

## Remarks

It has no `ErpPayment` (that row is the reason an AP exists), so nothing else says it is waiting. A row exists
exactly while the payment is held: `APEntryLoader._record_holds` writes it when a run holds the payment back and
removes it when a run reads the payment and files or drops it. The columns are what Treasury needs to find the
payment in ERP; ERP stays the record.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [counted_with](attributes/counted_with.md) | - |
| [currency_symbol](attributes/currency_symbol.md) | - |
| [document_holders](attributes/document_holders.md) | - |
| [first_seen](attributes/first_seen.md) | - |
| [number_payment](attributes/number_payment.md) | - |
| [objects](attributes/objects.md) | - |
| [partner_name](attributes/partner_name.md) | - |
| [payment_date](attributes/payment_date.md) | - |
| [payment_id](attributes/payment_id.md) | - |
| [reason](attributes/reason.md) | - |
| [voucher_no](attributes/voucher_no.md) | - |
| [waits_for](attributes/waits_for.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

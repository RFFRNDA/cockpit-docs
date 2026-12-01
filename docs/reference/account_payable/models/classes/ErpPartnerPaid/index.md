# ErpPartnerPaid

What ERP shows as paid to one partner in one currency on one day: the sum, and how many payments make it.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class ErpPartnerPaid
```

## Remarks

Every posted payment ERP types as money out to a supplier counts, whether or not it ever became an AP, as the rules
of `ap_entry_transform.MappedRow.counts_as_vendor_payment` say. Written whole by the sync
(`etl.vendor_paid.record_paid`), which replaces the table each run, so a payment ERP no longer holds is gone from it.

It hangs on the partner, not on the vendor: a vendor is its partners (`VendorSource`), so what a vendor was paid is
the rows of its partners, and merging two vendors (`Vendor.absorb`) moves the partners and with them the rows. The day
is `account_payment.payment_date`, the day treasury received the document and not the day it was paid (see`APEntry.treasury_received_date`); it is also the day the rupiah figure is priced at, as an AP's is.

DEBT: the day is the received day because the posted day is in ERP's status log, one read per payment for the ~32,000
posted payments (20 Nov 2026: 32,224). Reading the log for all of them removes it.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [amount](attributes/amount.md) | - |
| [currency](attributes/currency.md) | - |
| [objects](attributes/objects.md) | - |
| [paid_on](attributes/paid_on.md) | - |
| [partner](attributes/partner.md) | - |
| [payments](attributes/payments.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [of_vendor](methods/of_vendor.md) | The rows of every partner `vendor` holds, with `idr_figure` (the amount in rupiah at the rate of its day) and`idr_missing` (the payments of a day whose currency has no rate): the rule of `with_idr`, through `idr_amount`. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

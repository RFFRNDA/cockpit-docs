# standing_by_vendor

`{vendor id: VendorStanding}` of the open and paid APs this queryset keeps that have a vendor.

## Definition

- **Type:** Method
- **Namespace:** `account_payable.models`
- **Class:** `APEntryQuerySet`

```python
def standing_by_vendor(today)
```

## Remarks

The one place what a vendor is billed, has been paid and is still owed is added up: the vendor list, a vendor's
page and the approval matrix all read it, so a vendor reads the same three figures on each. Each is the sum of
the AP list's own column (`with_idr` and `with_idr_progress`, per AP, at the rate of the day it was received);
an alias cannot be summed as it is, so each is named in an annotation first. An AP ERP cancelled, or whose
payments the sync does not recognise, is neither open nor paid and is left out. An AP that lacks the rate for
any of the three (`_no_rate`, the flags `with_idr` and `with_idr_progress` carry) is counted once in `no_rate`.
DEBT: this runs the rate subqueries of `idr_amount` three times and the payment sums over every open and paid AP it
keeps, and its cost on Postgres at the size of prod is unmeasured, as for the AP list (marked on its Amount (IDR)
column). A Server-Timing reading of the vendor list and of the approval matrix (which reads it for the vendors of
the lines it draws) on staging, then a lateral join if it dominates, removes it.

## Parameters

| Parameter | Type | Default |
| :--- | :--- | :--- |
| `today` | - | - |

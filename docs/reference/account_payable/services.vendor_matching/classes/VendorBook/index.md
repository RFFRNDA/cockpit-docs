# VendorBook

What the vendor tables hold for the vendors of a run, in memory while the run decides them one row at a time.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.services.vendor_matching`

```python
class VendorBook(before_merge=None)
```

## Remarks

`load` reads the partners, sources, aliases and codes the run's rows name in a fixed number of statements;`resolve` is the rule of `resolve_vendor` over that copy, so a vendor an earlier row made, renamed or merged is
the one a later row finds; `flush` writes the new rows together. `resolve_vendor` is this with one row, so a CSV
import and a sync decide a vendor the same way.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [before_merge](attributes/before_merge.md) | Callback opsional yang dipanggil sebelum penggabungan dua vendor di database agar pemanggil dapat menulis perubahan tertunda lebih dahulu. |

## Methods

| Method | Description |
| :--- | :--- |
| [code](methods/code.md) | The `VendorErpCode` of ``vendor`` for ``code``, made when none is stored. |
| [flush](methods/flush.md) | Write what `partner` and `resolve` kept back: renamed partners, then the new vendors, sources and aliases. |
| [load](methods/load.md) | Read what the tables hold for ``entries`` (`Entry`), and make the partners they name that are missing. |
| [partner](methods/partner.md) | The `ErpPartner` of ERP partner ``partner_id`` as ERP gives it now (`erp_partner.remember`), kept for `flush`. |
| [resolve](methods/resolve.md) | ``(vendor, would_create)`` as `resolve_vendor` says it, over the rows `load` read and `resolve` changed. |

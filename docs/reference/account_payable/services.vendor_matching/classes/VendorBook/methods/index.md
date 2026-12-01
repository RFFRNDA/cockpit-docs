# Methods (VendorBook)

| Method | Description |
| :--- | :--- |
| [code](code.md) | The `VendorErpCode` of ``vendor`` for ``code``, made when none is stored. |
| [flush](flush.md) | Write what `partner` and `resolve` kept back: renamed partners, then the new vendors, sources and aliases. |
| [load](load.md) | Read what the tables hold for ``entries`` (`Entry`), and make the partners they name that are missing. |
| [partner](partner.md) | The `ErpPartner` of ERP partner ``partner_id`` as ERP gives it now (`erp_partner.remember`), kept for `flush`. |
| [resolve](resolve.md) | ``(vendor, would_create)`` as `resolve_vendor` says it, over the rows `load` read and `resolve` changed. |

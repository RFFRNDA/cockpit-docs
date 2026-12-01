# account_payable.services.vendor_matching

Vendor dari nama bebas: satu aturan, dipakai ETL AP, jalur CSV import, dan impor LC/SKBDN.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.vendor_matching`

## Remarks

`Vendor` dibuat lazy dari teks -- kalau namanya berpola pihak ketiga
("PT."/"CV.") vendornya dicari, dibuat kalau belum ada; kalau bukan pola itu
(nama orang, transfer internal) tidak dibuat sama sekali dan pemanggil dapat`None`. Aturan pembedanya sudah diuji empiris -- lihat rencana kerja`account_payable.etl` -- `supplier_rank`/`customer_rank` ERP tidak layak
dipakai, jadi pola nama tetap satu-satunya sinyal.

A vendor is found by what the caller knows of it, the strongest first: its ERP
partner (`ErpPartner`, tied to the vendor by `VendorSource`), the tax number (NPWP)
that partner gives, then a name it
went by before (`VendorAlias`). Whatever it is found or made by is remembered on
it, so a file naming a vendor ERP brought finds that same vendor. Two ERP partners
that give the same tax number are one legal entity, so they are one vendor: a
vendor already made for each is merged into one (`Vendor.absorb`). The ERP vendor
code is remembered too (`VendorErpCode`) but never searched: a vendor holds
several and one code sits on several vendors.

## Classes

| Class | Description |
| :--- | :--- |
| [Entry](classes/Entry/index.md) | What a caller gives `resolve_vendor` to tell a vendor, as `VendorBook.load` is given it for a whole run. |
| [VendorBook](classes/VendorBook/index.md) | What the vendor tables hold for the vendors of a run, in memory while the run decides them one row at a time. |

## Functions

| Function | Description |
| :--- | :--- |
| [clean_tax_number](functions/clean_tax_number.md) | The first of ``candidates`` that reads as an NPWP, as digits only; empty when none does. |
| [clean_vendor_code](functions/clean_vendor_code.md) | The ERP vendor code as `VendorErpCode` keeps it: trimmed and cut to the column, so one odd value stops no sync. |
| [counterparty_vendor](functions/counterparty_vendor.md) | The vendor a counterparty of a document typed in is, made when it is new; None for a name with no letter or digit. |
| [is_vendor_name](functions/is_vendor_name.md) | Not a person's name: it carries a legal form (`name_parts`), or is written "A/S", or ends ", BUT". |
| [name_parts](functions/name_parts.md) | ``(words, forms)`` of a vendor's name: the words that name it, lower case with no punctuation, and the legal forms it wrote (`_FORMS`, `_ENDING_FORMS` last), which are no part of the name itself. |
| [resolve_vendor](functions/resolve_vendor.md) | ``(vendor, would_create)`` untuk ``name``. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [IN_CHUNK](attributes/IN_CHUNK.md) | Ukuran potongan maksimum (`5000`) untuk daftar parameter klausa `IN` pada pembacaan tabel vendor secara batch. |
| [logger](attributes/logger.md) | Instance logger modul `account_payable.services.vendor_matching` untuk mencatat penggabungan vendor dengan NPWP sama. |
| [WRITE_BATCH](attributes/WRITE_BATCH.md) | Ukuran batch (`1000`) untuk operasi `bulk_create` dan `bulk_update` saat `VendorBook` menyimpan data. |

# Functions (account_payable.services.vendor_matching)

| Function | Description |
| :--- | :--- |
| [clean_tax_number](clean_tax_number.md) | The first of ``candidates`` that reads as an NPWP, as digits only; empty when none does. |
| [clean_vendor_code](clean_vendor_code.md) | The ERP vendor code as `VendorErpCode` keeps it: trimmed and cut to the column, so one odd value stops no sync. |
| [counterparty_vendor](counterparty_vendor.md) | The vendor a counterparty of a document typed in is, made when it is new; None for a name with no letter or digit. |
| [is_vendor_name](is_vendor_name.md) | Not a person's name: it carries a legal form (`name_parts`), or is written "A/S", or ends ", BUT". |
| [name_parts](name_parts.md) | ``(words, forms)`` of a vendor's name: the words that name it, lower case with no punctuation, and the legal forms it wrote (`_FORMS`, `_ENDING_FORMS` last), which are no part of the name itself. |
| [resolve_vendor](resolve_vendor.md) | ``(vendor, would_create)`` untuk ``name``. |

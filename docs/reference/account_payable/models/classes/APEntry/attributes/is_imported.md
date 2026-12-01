# is_imported

Made by the LC/SKBDN import: the document, not ERP, decides its amount and vendor.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `APEntry`

## Remarks

Only the LC/SKBDN origin: the sync never files an ERP payment under a payables CSV row, so the question
does not arise for one. The rule is `APEntryQuerySet.imported`.

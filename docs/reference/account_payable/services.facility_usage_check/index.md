# account_payable.services.facility_usage_check

Does a document of the bank's recap have its AP, and does ERP bear out what the bank says of its UPAS?

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.facility_usage_check`

## Remarks

Read when the page is drawn and stored nowhere, so an AP that is typed, corrected or marked opened, a debit the sync
reads, or a recap that is replaced or deleted changes the answer at once, as `obligo_check` does for an Obligo line. A
fact, never that the bank is wrong: the AP may only not have been typed yet, and ERP may only not have the voucher.

Two comparisons, the first for every document and the second for SKBDN and LC only, since the sync reads a debit only
for those two instruments (`ap_entry_transform`) and a guarantee has none in ERP:

- against the APs of the register, by the document's number as `document_key` folds it, never by a prefix: the number
  is read whole because an SKBDN of another bank may not start as the sampled ones do. Only about 16% of the vouchers
  that name an SKBDN carry a number at all, so nothing here reads a number out of a voucher text; a debit reaches a
  document through the AP the sync filed it under, by `ErpPayment.kind`;
- against the debits ERP holds for that number: `ErpPayment` of the kind `DEBIT` under the APs that carry it. Only
  whether there is one is compared, not how many for each stage (not every stage has one debit, and three of 13 sampled
  numbers had more than one).

Whether "ERP holds no debit" means the stage is not repaid there is not known: a voucher with no number cannot be joined
to a document, and the sync holds back a debit whose number it cannot read, so the sentence says only what is not there.

## Classes

| Class | Description |
| :--- | :--- |
| [Finding](classes/Finding/index.md) | - |

## Functions

| Function | Description |
| :--- | :--- |
| [attach](functions/attach.md) | `documents` (which come with what `check` reads) as a list, each given its `findings`: the one way every reader of the recap finds what is odd about them. |
| [check](functions/check.md) | `{document pk: tuple of Finding}` for `documents`, which come with `instrument`, `vendor`, `project` and `stages` read. A few queries however many documents there are: the LC/SKBDN register read once, and the debits counted per AP. |
| [reading](functions/reading.md) | `documents` (a queryset of `FacilityUsageDocument`) with what `check` reads, what every reader asks for at least. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CANDIDATES_NAMED](attributes/CANDIDATES_NAMED.md) | - |
| [DEBITED_RUNNING](attributes/DEBITED_RUNNING.md) | - |
| [EXPIRY_DIFFERS](attributes/EXPIRY_DIFFERS.md) | - |
| [NO_AP](attributes/NO_AP.md) | - |
| [NO_DEBIT](attributes/NO_DEBIT.md) | - |
| [NOT_OPENED](attributes/NOT_OPENED.md) | - |
| [NUMBER_DIFFERS](attributes/NUMBER_DIFFERS.md) | - |
| [ONLY_FROM_ERP](attributes/ONLY_FROM_ERP.md) | - |
| [OTHER_VENDOR_OR_PROJECT](attributes/OTHER_VENDOR_OR_PROJECT.md) | - |
| [RESULTS](attributes/RESULTS.md) | - |
| [WHY](attributes/WHY.md) | - |

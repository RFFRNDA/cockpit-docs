# has_kyc_document

Did this investor upload anything an administrator can verify?

## Definition

- **Type:** Attribute
- **Namespace:** `shipfund.models`
- **Class:** `Investor`

## Remarks

Any document on the profile counts: `Document.clean` only lets the KYC
category attach to an investor. `exists()` reuses the `dokumen` prefetch
when there is one, so the review queue costs no query per row. An unsaved
profile cannot own a document, and its related manager would raise.

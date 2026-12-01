# account_payable.services.duplicate_analytics

Pairs of APs that look like the same bill, found when they are read.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.duplicate_analytics`

## Remarks

Two rules, each a `DuplicatePair.rule`: the same document number, or the same vendor and amount. A pair is
never stored: nothing reviews one yet, and a stored pair goes stale as soon as an AP changes.`account_payable_duplicatedetection` held them, rebuilt by a button, until migration 0042 dropped it.

## Classes

| Class | Description |
| :--- | :--- |
| [DuplicateAnalyticsService](classes/DuplicateAnalyticsService/index.md) | Layanan untuk mendeteksi pasangan `APEntry` berindikasi duplikat langsung dari database saat dibaca. |
| [DuplicatePair](classes/DuplicatePair/index.md) | `entry2` looks like a copy of `entry1`, the oldest AP of its group, by `rule`. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CONFIDENCE](attributes/CONFIDENCE.md) | Pemetaan kode aturan deteksi duplikat (`SAME_DOCUMENT`, `SAME_VENDOR_AMOUNT`) ke nilai keyakinannya (`1.0` dan `0.85`). |
| [SAME_DOCUMENT](attributes/SAME_DOCUMENT.md) | Konstanta kode aturan (`'document_number'`) untuk pasangan AP yang memiliki nomor dokumen identik. |
| [SAME_VENDOR_AMOUNT](attributes/SAME_VENDOR_AMOUNT.md) | Konstanta kode aturan (`'vendor_amount'`) untuk pasangan AP yang memiliki vendor dan nominal sama. |

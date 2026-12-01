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
| [DuplicateAnalyticsService](classes/DuplicateAnalyticsService/index.md) | - |
| [DuplicatePair](classes/DuplicatePair/index.md) | `entry2` looks like a copy of `entry1`, the oldest AP of its group, by `rule`. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [CONFIDENCE](attributes/CONFIDENCE.md) | - |
| [SAME_DOCUMENT](attributes/SAME_DOCUMENT.md) | - |
| [SAME_VENDOR_AMOUNT](attributes/SAME_VENDOR_AMOUNT.md) | - |

# posted_range

`(first, last)`: the earliest and the latest day a payment of this batch turned posted in ERP, per its status log.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

Both None when no payment of the batch has one. Read from `with_posted_range` when the batch came from it, so a
list of batches costs no query per batch; asked of the database once, and kept, when it did not.

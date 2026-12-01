# status

'draft' \| 'reviewing' \| 'in_review' \| 'finalized' \| 'recorded'.

## Definition

- **Type:** Attribute
- **Namespace:** `account_payable.models`
- **Class:** `PaymentBatch`

## Remarks

Not yet submitted is 'reviewing' while the latest review event is 'review_started' (a Treasury head holds the
draft), else 'draft'. Only an unsubmitted batch reads its events.

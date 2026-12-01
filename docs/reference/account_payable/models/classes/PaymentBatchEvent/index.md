# PaymentBatchEvent

One thing that happened to a proposal, who did it and when. Never edited or deleted.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentBatchEvent
```

## Remarks

The phase of a draft (`PaymentBatch.status`: 'draft' or 'reviewing') is read from the latest review event, and
who started the review (`PaymentBatch.reviewer`) from its `by`. No constraint limits how often a draft is
reviewed and returned.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [at](attributes/at.md) | - |
| [audit_prefetch](attributes/audit_prefetch.md) | - |
| [batch](attributes/batch.md) | - |
| [by](attributes/by.md) | - |
| [kind](attributes/kind.md) | - |
| [KIND_CHOICES](attributes/KIND_CHOICES.md) | - |
| [REVIEW_KINDS](attributes/REVIEW_KINDS.md) | - |
| [REVIEW_RETURNED](attributes/REVIEW_RETURNED.md) | - |
| [REVIEW_STARTED](attributes/REVIEW_STARTED.md) | - |
| [SUBMITTED](attributes/SUBMITTED.md) | - |

## Methods

| Method | Description |
| :--- | :--- |
| [save](methods/save.md) | - |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

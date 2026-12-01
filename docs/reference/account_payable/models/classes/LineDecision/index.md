# LineDecision

One person's approve/reject on one batch line in one stage: a cell of the matrix.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class LineDecision
```

## Remarks

The review stage is the cells of the people with a column in the Treasury review (`PaymentBatch.review_stage_ids`),
who go on changing them until the finalize; the approval stage is what the other members of the matrix answer once the
proposal is submitted, the finalizer's decision included. Hers is written only by her answer, or by `finalize` for the
lines she took the starting answers on. A person who holds both has a row in each, so who may review and who may
finalize stays a matter of Access Control and the two never read as one answer. The stage says whose column the
cell is in, not when it was written.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [APPROVAL](attributes/APPROVAL.md) | - |
| [approved](attributes/approved.md) | - |
| [audit_prefetch](attributes/audit_prefetch.md) | - |
| [carried](attributes/carried.md) | Is this a suggestion from her own earlier answer, not from what the others answered? |
| [decided_at](attributes/decided_at.md) | - |
| [decided_by](attributes/decided_by.md) | - |
| [line](attributes/line.md) | - |
| [objects](attributes/objects.md) | - |
| [remark](attributes/remark.md) | - |
| [REVIEW](attributes/REVIEW.md) | - |
| [stage](attributes/stage.md) | - |
| [STAGE_CHOICES](attributes/STAGE_CHOICES.md) | - |
| [suggested](attributes/suggested.md) | - |
| [verdict](attributes/verdict.md) | 'approved' or 'rejected': the word the matrix and its PDF give the answer. |

## Methods

| Method | Description |
| :--- | :--- |
| [suggestion](methods/suggestion.md) | An answer `user_id` may press to make it hers: not saved, drawn only to her, never read as an answer. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | - |

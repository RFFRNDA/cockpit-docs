# Methods (PaymentBatchQuerySet)

| Method | Description |
| :--- | :--- |
| [create_draft](create_draft.md) | A new, empty draft made by `by`; any number of drafts may be open at once. |
| [draft_for](draft_for.md) | `(draft, made)`: the draft lines go into, made only when this is called, which is when there is a line to add. |
| [drafts](drafts.md) | The proposals in the draft phase: not submitted, and not under review (`PaymentBatch.status` 'draft'). |
| [in_review](in_review.md) | The proposals the CEO is deciding: submitted and not finalized (`PaymentBatch.status` 'in_review'). |
| [labels](labels.md) | `{pk: label}` for every number in `pks`: how each proposal is named, or `#pk` alone for one that is gone. |
| [newest_first](newest_first.md) | The proposals in the order the proposal list shows them: the newest first, the later pk first among equals. |
| [of_kind](of_kind.md) | The proposals of the same kind as `by` works in: a trial run (a demo persona's) or a real one. |
| [reviewing](reviewing.md) | The proposals a reviewer has locked and not returned or submitted (`PaymentBatch.status` 'reviewing'). |
| [target_draft](target_draft.md) | The newest draft-phase proposal of `by`'s kind, or None: where a line goes when its person does not pick a draft. |
| [unsubmitted](unsubmitted.md) | The proposals not submitted yet: a draft or one under review (`PaymentBatch.status` 'draft' or 'reviewing'). |
| [with_posted_range](with_posted_range.md) | Annotate `first_posted_on` and `last_posted_on`: the earliest and the latest day ERP's status log shows a payment of the batch turned posted (`ErpPayment.posted_on`); None for both when no payment has one. |
| [with_unpaid_lines](with_unpaid_lines.md) | Annotate `unpaid_lines`: for a recorded batch, its lines whose installment is not paid any more. |

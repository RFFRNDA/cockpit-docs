# InstallmentQuerySet

QuerySet kustom untuk `Installment` yang menyaring status persetujuan, pembayaran, keterlibatan batch, dan anotasi status ERP maupun standing.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.QuerySet`

```python
class InstallmentQuerySet
```

## Methods

| Method | Description |
| :--- | :--- |
| [approved](methods/approved.md) | Installments whose approval by the finalizer (CEO) counts: approved on record and not on hold. |
| [approved_on_record](methods/approved_on_record.md) | Installments the finalizer (CEO) approved in a finalized batch, whether or not ERP took the payment back since. |
| [editable](methods/editable.md) | Never in a batch and with no payment out, posted in ERP or recorded by treasury: what may still change or go. |
| [free](methods/free.md) | May go into a new batch: not paid (`unpaid`), not in a batch still open, not approved by the finalizer. |
| [held_by](methods/held_by.md) | `{pk: batch pk}` of the proposal holding each row here: an open one, a recorded one, or the one the CEO approved it in. |
| [in_draft_proposal](methods/in_draft_proposal.md) | The rows on a line of a draft-phase proposal. `of` is accepted for the callers written when a draft was its creator's, and not read. |
| [locked](methods/locked.md) | In a batch still open, or approved by the finalizer (`approved`, so not on hold): spoken for, paid or not yet. |
| [paid](methods/paid.md) | Paid: `Installment.is_paid` is true. Whatever is not `unpaid`, so the two cannot disagree (a test holds them). |
| [pending](methods/pending.md) | Not approved yet, of an AP still open in ERP: money still to go out. |
| [recorded](methods/recorded.md) | On a line of a recorded batch: the payment was already out when the list was made. |
| [refused_by_open_batch](methods/refused_by_open_batch.md) | `{pk: code}` of the rows here that cannot go into a new open batch: 'ap_not_open', 'paid' or 'in_another_batch'. |
| [refused_by_record](methods/refused_by_record.md) | `{pk: code}` of the rows here that cannot go into a recorded batch: 'not_paid' or 'in_another_batch'. |
| [rejected_batches](methods/rejected_batches.md) | `{installment pk: batch pk}`: the latest finalized batch whose finalizer (CEO) rejected each one here. |
| [taken_back](methods/taken_back.md) | ERP took the payment back: not paid, no live ERP payment realizes it, and ERP dropped one or more of its payments. |
| [unpaid](methods/unpaid.md) | Not paid: `Installment.is_paid` is false, whatever batch it sits in. |
| [with_erp_state](methods/with_erp_state.md) | Annotate `erp_state`, for every row in one query: 'paid', 'taken_back' or '' (see `paid`, `taken_back`). |
| [with_held](methods/with_held.md) | Annotate `held`: the installment sits on a line of a draft-phase proposal (`in_draft_proposal`). |
| [with_paid_amount](methods/with_paid_amount.md) | Annotate `paid_amount`: what the posted ERP payments tied to the installment add up to; None with no such payment. |
| [with_standing](methods/with_standing.md) | Annotate `standing`, for every row in one query: 'paid', 'approved', 'in_batch', 'linked' or 'free'. |

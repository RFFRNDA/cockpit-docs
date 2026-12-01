# Methods (APEntry)

| Method | Description |
| :--- | :--- |
| [absorb](absorb.md) | Take everything of `other`, a second AP of this AP's LC/SKBDN document and vendor, into this AP and delete it. |
| [absorb_refusal](absorb_refusal.md) | Why `other`, a second AP of this AP's LC/SKBDN document and vendor, cannot be taken into this one; None when it can. |
| [age_days](age_days.md) | Whole days since `aging_start`; 0 without it. |
| [amount_idr_from](amount_idr_from.md) | `amount` in IDR at the rate of the day treasury received it, else today. |
| [apply_ties](apply_ties.md) | `by`, who proposes payments (Treasury), ties each of `pairs` (`suggest_ties`), then sizes the installment left to pay. |
| [audit_facts](audit_facts.md) | What the log keeps of this AP when someone changes or deletes it, as `{field: text}`. |
| [cover_surplus](cover_surplus.md) | Make each posted payment of this AP pay the free installments its surplus covers; returns how many it took. |
| [delete_imported](delete_imported.md) | `by`, who holds the Delete level of `rbac.LC`, deletes this AP and its installments; returns how many installments went. |
| [deletion_plan](deletion_plan.md) | What deleting this AP takes with it, read once as a `DeletionPlan` for the dialog, the delete and the log row. |
| [deletion_refusal](deletion_refusal.md) | `(code, message)` saying why this AP cannot be deleted by hand, or None when it can. Reads, takes no lock. |
| [derive_installments](derive_installments.md) | Give every live ERP payment without an installment one, within what is still unscheduled. |
| [derive_installments_of_paid](derive_installments_of_paid.md) | `derive_installments` for an AP that is paid, which that one refuses. |
| [derive_locked](derive_locked.md) | `{pk: DerivedInstallments}` of `derive_installments` for each of the payables `ids`, held locked and open. |
| [erp_payment_summary](erp_payment_summary.md) | What the ERP payments add up to per state, as `ErpStateTotal`s: known states first, then the rest. |
| [keeper_of](keeper_of.md) | The AP that keeps an LC/SKBDN document which `entries`, APs of one vendor, hold twice; None when a person chooses. |
| [link_payments](link_payments.md) | Point each live ERP payment without an installment at a matching one, except those treasury let go of. |
| [link_payments_of](link_payments_of.md) | `link_payments` for each of the payables `ids`: the payments, then the free installments, read once for all of them. |
| [manual_payments](manual_payments.md) | The payments Treasury recorded outside ERP on this AP's installments (`ManualPayment`). |
| [priority](priority.md) | Sort key, highest first: `weight`, then IDR amount, then age. No rate sorts last. |
| [proposal_answers](proposal_answers.md) | The reviewers' answers (`LineDecision`) on `proposal_lines`: what leaves a proposal with this AP. |
| [proposal_lines](proposal_lines.md) | This AP's lines in the payment proposals of any stage (`PaymentBatchLine`), by proposal. |
| [purge_unpayable](purge_unpayable.md) | Take out of this AP the payments whose stored kind is one of `kinds` (no payable), and the ERP ids in `also` (payments the sync files again on their own, `notice` telling the reviewers who lose an answer why), and the AP when nothing else is on it; `Purged` says what went. |
| [refresh_amount](refresh_amount.md) | Set `amount` to the sum of the live ERP payments. |
| [schedule_installments](schedule_installments.md) | Create one `Installment` per `(amount, due_date)` in `schedule`; due_date may be None. |
| [schedule_remainders](schedule_remainders.md) | `schedule_installments([(amount, None)])` for each AP of `splits`, `{pk: amount}`; returns the installments made, in key order. |
| [scheduled_amount](scheduled_amount.md) | What the installments of this AP add up to, each at `settled_amounts`. |
| [set_installments](set_installments.md) | Bring this AP's editable installments to `rows`, a list of `(id or None, amount, due_date)`. |
| [settle_posted_payments](settle_posted_payments.md) | `apply_ties` for the posted payments of this AP that pay nothing: ERP paid them, so they need no confirming. |
| [settled_amounts](settled_amounts.md) | `{installment pk: amount}` of this AP, an installment ERP paid for less than its amount at what was paid. |
| [suggest_ties](suggest_ties.md) | `TiePair`s of live ERP payments that pay nothing and free installments, for treasury to confirm; writes nothing. |
| [to_idr](to_idr.md) | `amount` of this AP's currency in IDR at the rate in force on `day`. |
| [unscheduled_amount](unscheduled_amount.md) | `amount` not yet split into installments, in the AP's own currency. |
| [weight](weight.md) | Payment priority from 1 to 25: age score times IDR size score, each 1 to 5. |

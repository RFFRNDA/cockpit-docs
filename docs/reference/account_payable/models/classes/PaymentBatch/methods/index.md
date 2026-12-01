# Methods (PaymentBatch)

| Method | Description |
| :--- | :--- |
| [add_installments](add_installments.md) | Add lines for `installments`, put there by `by`; returns the number of lines created. |
| [answer_plan](answer_plan.md) | The `AnswerPlan` of `by` answering the lines with these ids (`among`, this proposal's) as `approved`. |
| [apply_erp_changes](apply_erp_changes.md) | Clean the draft of the lines ERP has moved past; `by` must be able to propose payments (Treasury). |
| [approval_history](approval_history.md) | What happened to the proposal, oldest first, as `HistoryStep`s: made, the review's start, return and submit, each person's answers per stage, and the finalize. Read from what is stored, nothing more: an answer a person changed, or one that was dropped, leaves no trace here (`LineDecision` keeps the latest). The answers of a person in one stage show in two steps when some were written before the submit and some after (`HistoryStep.after_submit`). A recorded proposal has no decisions, so its history is the one step of being made. The answers of a column`hidden_column_ids(viewer)` names are left out. |
| [approved_total_idr_for](approved_total_idr_for.md) | IDR total of the lines `user` approved; None if one has no rate. |
| [balance_for](balance_for.md) | Opening balance left if `user`'s column were followed; `lines` and `decisions` as for `approved_total_idr_for`. |
| [carried_answers](carried_answers.md) | `{line pk: LineDecision}`: what `by` approved on the same termin in the last proposal the finalizer rejected it in. |
| [cash_total_idr_for](cash_total_idr_for.md) | IDR total of the lines `user` approved that are paid out of cash; None if one has no rate. |
| [choose_opening_balance](choose_opening_balance.md) | Rest this proposal on the balances that stand on `day`, in place of what it rested on or would take unasked. |
| [clean_title](clean_title.md) | `text` trimmed and cut at `NOTE_LENGTH`: the one rule for a title a person wrote and for one made from the default name. |
| [column_refusal](column_refusal.md) | `(code, message)` of why `by` may not write her own column in the phase the proposal is in, else None. |
| [column_users](column_users.md) | `[(user, tier or None), ...]` for the matrix columns, `tier` being `rbac.tier(user)`. |
| [copy_decisions](copy_decisions.md) | Make `to_user`'s column a copy of `from_user`'s: a line `from_user` left open is cleared too. |
| [currency_positions_for](currency_positions_for.md) | `[CurrencyPosition]` of `user`'s column, one per currency, rupiah first; empty when all of it is rupiah. |
| [decide](decide.md) | `by`, who sits in the matrix, approves or rejects one line; the remark is optional. |
| [decide_all](decide_all.md) | `by` approves, or rejects, the lines with these ids (`among`) in their own column; returns the `AnswerPlan` done. |
| [deciders_done](deciders_done.md) | Has every column that decides before the final one answered every line? Only then does the final one have starting answers. |
| [deciders_progress](deciders_progress.md) | The `DecidersProgress` of the columns that decide before the final one. |
| [decisions_by_cell](decisions_by_cell.md) | `{(line id, user id): LineDecision}`: the cells of this batch's matrix that hold a decision, in one query. |
| [discard](discard.md) | Throw the proposal away with its lines; the installments stay, free to reuse. |
| [discard_refusal_for](discard_refusal_for.md) | Why `by` cannot discard this proposal as a `DiscardRefusal`; None when they can. The one rule of the discard. |
| [download_filename](download_filename.md) | The name of a file made from this proposal: its title as people see it, then `extension` ('xlsx', 'pdf'). |
| [drop_opening_balance](drop_opening_balance.md) | Take `row` off what this proposal rests on, at any stage: whoever deletes that allocation decides, not this proposal. |
| [final_column_waits](final_column_waits.md) | Is the proposal in review with a column ahead of the final one still to answer? |
| [finalize](finalize.md) | `by`, who may finalize (the CEO), closes the batch; their column becomes the decision. |
| [get_additional_data](get_additional_data.md) | What `auditlog` keeps on each row of this proposal: the stage it was at, which is no column. A delete row reads it before the events are gone (`audit.batch`), so it says how far the proposal had come when it was thrown away. |
| [has_review_column](has_review_column.md) | Does `user` have a column in the review of this proposal now? The answer `review_columns` gives, for one person. |
| [hidden_column_ids](hidden_column_ids.md) | Ids of the people whose column `viewer` may not read yet: whoever finalizes, until the columns ahead of hers have answered. |
| [hidden_columns](hidden_columns.md) | `{batch id: ids}` of the columns `viewer` may not read yet in `batches`: the form `without_hidden` and `disputed` take. |
| [idr_by_installment](idr_by_installment.md) | `{installment id: IDR amount or None}` for every line, converted once. |
| [is_trial](is_trial.md) | A trial run: a demo persona made it, so its matrix is the demo people's (`here` is `seating.read()`). |
| [lines_no_longer_paid](lines_no_longer_paid.md) | The lines of a recorded batch whose installment is not paid any more; none for any other batch. |
| [matrix_refusal_text](matrix_refusal_text.md) | Why this batch has no approval matrix to download, as a sentence; None when it has one. |
| [may_change_lines](may_change_lines.md) | Whether `by` may change the lines of a draft: the Edit level of `PROPOSALS`. Whether this is a draft is `_lock`'s. |
| [may_choose_balance](may_choose_balance.md) | Whether `by` may choose the allocation this proposal rests on now: not once it is final, and with `PROPOSALS` Change. |
| [may_set_note](may_set_note.md) | Whether `by` may change the title of this proposal: at any stage, with `PROPOSALS` Change. |
| [may_unlink_balance](may_unlink_balance.md) | Whether `by` may take the allocation off this proposal: they may choose it, and a choice or a submit pinned one. |
| [newer_opening_balances](newer_opening_balances.md) | The rows written after the ones this proposal rests on that change what stands on its day, until it is finalized. |
| [open_review_columns](open_review_columns.md) | `[(user, lines left)]`: the review columns, the reviewer's own apart, that have lines without an answer. |
| [price_lines](price_lines.md) | Fill `idr_by_installment` at `rates` from the lines already loaded, with `installment__ap_entry`: no query. |
| [prime_opening_balances](prime_opening_balances.md) | Read what the drafts among `batches` take for today once, so a list costs a few queries and not a few per draft. The caller prefetches `balance_pins`. With two drafts nothing is taken, so nothing is read for them. |
| [prime_week_ordinals](prime_week_ordinals.md) | Work out `week_ordinal` of every submitted batch in `batches` with no query. |
| [record](record.md) | A recorded batch of `installments`, made by `by`, who proposes payments (Treasury); returns it. |
| [refresh_from_db](refresh_from_db.md) | Memuat ulang field `PaymentBatch` dari database sekaligus menghapus cache internal pembacaan saldo pembukaan. |
| [remove_line](remove_line.md) | Take one line out of the draft. The installment stays, free to reuse. |
| [remove_lines](remove_lines.md) | Take lines out of the proposal under one lock, while it is at one of `stages`. The installments stay, free to reuse. |
| [return_to_draft](return_to_draft.md) | Unlock a proposal under review, so Treasury may change its lines again. Any `SUBMIT` holder may, a stand-in included. |
| [review_columns](review_columns.md) | The people with a column in the Treasury review, in matrix order: the holders of `REVIEW`, the reviewer among them if she holds it. |
| [review_line](review_line.md) | `by` approves or rejects one line of the proposal under review, in her own column; the remark is optional. |
| [review_participant_ids](review_participant_ids.md) | Ids of the people who had a column in the review, which the matrix still draws after the submit. |
| [review_progress](review_progress.md) | `(decided, total)`: the lines `by` has decided, of all the lines here. `by` defaults to the reviewer; with none, nothing is decided. |
| [review_stage_ids](review_stage_ids.md) | Ids of the people whose cells in the matrix are their review answers: the participants who do not also hold the final approval. |
| [seated](seated.md) | The `people` who belong to this batch's matrix: the demo people in a trial run, everyone else in a real one. |
| [set_line_remark](set_line_remark.md) | Replace the remark on `line` ('' for none), trimmed; refused above `PaymentBatchLine.REMARK_LENGTH`. |
| [set_note](set_note.md) | Replace the title of this proposal, trimmed and cut at `NOTE_LENGTH`; '' goes back to `default_title` (`title`). |
| [stale_lines](stale_lines.md) | The lines ERP has moved past, each carrying `erp_state`: 'paid' or 'taken_back'. None for a recorded batch. |
| [stale_token](stale_token.md) | A digest of the lines ERP moved past, `stale` being their `(line pk, erp_state)` pairs. |
| [start_review](start_review.md) | The head of Treasury (`SUBMIT`) takes the draft into review: it is locked for Treasury and `by` is its reviewer. |
| [starting_answers](starting_answers.md) | `{line pk: (approved, remark)}`: what the columns before the final one answered alike, once they all answered. |
| [starting_digest](starting_digest.md) | A digest of `starting_answers`, remarks included: what the finalize dialog carries, so a click writes what the person read. |
| [submit](submit.md) | The reviewer sends the proposal under review to the matrix. |
| [unanswered](unanswered.md) | `[(user, lines left)]`: each column of a proposal in the matrix, the final one included, that has lines still to answer. |
| [unlink_opening_balance](unlink_opening_balance.md) | Take every pinned balance off this proposal, the way back from `choose_opening_balance`. |
| [vendor_total_idr](vendor_total_idr.md) | `(IDR total, line count)` of the lines of this proposal whose AP is `vendor_id`'s; the total is None if one has no rate. |
| [with_starting_answers](with_starting_answers.md) | `cells` (`decisions_by_cell`) and, for `viewer`, who finalizes, what the columns before hers agreed on. |

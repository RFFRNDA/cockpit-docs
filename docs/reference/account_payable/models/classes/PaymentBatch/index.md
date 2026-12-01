# PaymentBatch

Installments treasury proposes together, decided per line in a matrix; or recorded once they were paid.

## Definition

- **Type:** Class
- **Namespace:** `account_payable.models`
- **Bases:** `models.Model`

```python
class PaymentBatch
```

## Remarks

Rows are installment lines, columns are people (`column_users`). The
column of whoever finalizes is the final decision and `finalize` freezes
it. `status` is derived from the timestamps, and for an unsubmitted batch from its`PaymentBatchEvent` log, so it cannot disagree with them.

A draft is Treasury's shared work: any person who proposes payments edits it. The head of Treasury (`SUBMIT`)
takes it into review (`start_review`), which locks it and shows the matrix with the columns of everyone who
holds `REVIEW` (`review_columns`): each decides the lines in her own column (`review_line`), they see one
another's, and the head of Treasury submits (`submit`). The final column then starts from what the approvers
answered alike (`starting_answers`); the review columns are kept (`ReviewParticipant`) and their holders go on
answering in them until the finalize.

A recorded batch (`record`) is the list of what one payment run paid, made after the payments were posted
in ERP. Nobody decided anything in it: it has lines and no decisions, and no finalizer.

Who may do what is a capability of the person (`account_payable.rbac`),
asked of the user each method receives; the batch keeps no list of seats.

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ANY_STATUS](attributes/ANY_STATUS.md) | Tuple seluruh kode status proposal termasuk `'recorded'` untuk penguncian baris di segala fase. |
| [audit_prefetch](attributes/audit_prefetch.md) | Tuple relasi (`events`,) yang di-prefetch oleh `audit.batch` sebelum penghapusan proposal. |
| [balance_day](attributes/balance_day.md) | The day this proposal is priced at: today for a draft, the day it was submitted. The day of the balances it rests on is `opening_balance_day`. |
| [created_at](attributes/created_at.md) | Timestamp pembuatan proposal pembayaran. |
| [created_by](attributes/created_by.md) | Relasi foreign key ke pengguna pembuat proposal pembayaran. |
| [default_title](attributes/default_title.md) | The name a proposal has before anyone titles it: the week it was submitted in, and which of that week's it was from the second on. |
| [finalized_at](attributes/finalized_at.md) | Timestamp penutupan akhir proposal oleh finalizer atau pencatatan batch `recorded`. |
| [finalized_by](attributes/finalized_by.md) | Relasi opsional ke pengguna finalizer yang menutup proposal (null untuk batch `recorded` atau yang belum final). |
| [has_matrix](attributes/has_matrix.md) | Whether this proposal's page draws the approval matrix (`MATRIX_STAGES`); the one rule the page, the answers panel of a line and the workbook read. |
| [is_in_review](attributes/is_in_review.md) | Submitted and not finalized (`status` 'in_review'), read off the two columns: unlike `status`, never the events of a draft. |
| [is_recorded](attributes/is_recorded.md) | Properti boolean yang bernilai benar jika `finalized_at` terisi sementara `finalized_by_id` bernilai null. |
| [label](attributes/label.md) | `title (#pk)`: how a proposal is named where two of them can share a title (`_shared_with`, the allocation calendar). |
| [label_suffix](attributes/label_suffix.md) | The part of `label` after the title: the number, which no retitling changes. |
| [LIFECYCLE](attributes/LIFECYCLE.md) | Tuple urutan fase hidup proposal pembayaran dari `'draft'` sampai `'finalized'`. |
| [lifecycle](attributes/lifecycle_2.md) | `LIFECYCLE` as (status, 'done' \| 'now' \| 'next') pairs for the path drawn in the page header; empty when recorded. |
| [MATRIX_STAGES](attributes/MATRIX_STAGES.md) | Tuple status proposal (`'reviewing'`, `'in_review'`, `'finalized'`) yang menampilkan approval matrix per penilai. |
| [note](attributes/note.md) | Judul teks proposal pembayaran yang ditampilkan dan dapat disunting. |
| [NOTE_LENGTH](attributes/NOTE_LENGTH.md) | Batas maksimum panjang karakter (`200`) untuk judul proposal pada `clean_title`. |
| [objects](attributes/objects.md) | Manager bawaan `PaymentBatch` yang menggunakan `PaymentBatchQuerySet`. |
| [opening_balance](attributes/opening_balance.md) | IDR cash on hand the decision is made against, or None: no balance written for the day, or one without a rate. |
| [opening_balance_day](attributes/opening_balance_day.md) | The day of the balances this proposal reads, the latest day any of its rows was written; None without rows. |
| [opening_balance_lines](attributes/opening_balance_lines.md) | `[(finance.OpeningBalance row, its IDR)]`, IDR first; empty when none was chosen or taken. |
| [opening_balance_note](attributes/opening_balance_note.md) | 'missing' when the proposal rests on no balance, else ''. A reader is told only that nothing was chosen or taken. |
| [opening_balance_priced](attributes/opening_balance_priced.md) | `opening_balance_lines` with the rate each foreign amount was priced at, and who else rests on the row, as`PricedBalance` lines. |
| [posted_range](attributes/posted_range.md) | `(first, last)`: the earliest and the latest day a payment of this batch turned posted in ERP, per its status log. |
| [proposed_total_idr](attributes/proposed_total_idr.md) | IDR total of every line; None if one line's currency has no rate. |
| [reviewed_by_id](attributes/reviewed_by_id.md) | The id of whoever started the review this batch went through, from the draft's lock on: also once it is submitted. |
| [reviewer](attributes/reviewer.md) | The user who started the review the batch is under now, or None unless its `status` is 'reviewing'. |
| [status](attributes/status.md) | 'draft' \| 'reviewing' \| 'in_review' \| 'finalized' \| 'recorded'. |
| [STATUS_LABELS](attributes/STATUS_LABELS.md) | Pemetaan kode status proposal ke label tampilannya di antarmuka, PDF, dan metrik. |
| [submitted_at](attributes/submitted_at.md) | Timestamp saat proposal diajukan ke approval matrix atau dicatat. |
| [title](attributes/title.md) | What people call the proposal: its title (`note`), or `default_title` when there is none. |
| [UNFINALIZED](attributes/UNFINALIZED.md) | Tuple status proposal sebelum finalisasi (`'draft'`, `'reviewing'`, `'in_review'`) ketika saldo alokasi masih dapat dipilih. |
| [UNSUBMITTED_STAGES](attributes/UNSUBMITTED_STAGES.md) | Tuple status proposal sebelum pengajuan (`'draft'`, `'reviewing'`) yang barisnya masih dapat dicabut oleh sync. |
| [week_ordinal](attributes/week_ordinal.md) | 1 for the first batch submitted in its week, 2 for the next, and so on; None for a draft and a recorded batch. |

## Methods

| Method | Description |
| :--- | :--- |
| [add_installments](methods/add_installments.md) | Add lines for `installments`, put there by `by`; returns the number of lines created. |
| [answer_plan](methods/answer_plan.md) | The `AnswerPlan` of `by` answering the lines with these ids (`among`, this proposal's) as `approved`. |
| [apply_erp_changes](methods/apply_erp_changes.md) | Clean the draft of the lines ERP has moved past; `by` must be able to propose payments (Treasury). |
| [approval_history](methods/approval_history.md) | What happened to the proposal, oldest first, as `HistoryStep`s: made, the review's start, return and submit, each person's answers per stage, and the finalize. Read from what is stored, nothing more: an answer a person changed, or one that was dropped, leaves no trace here (`LineDecision` keeps the latest). The answers of a person in one stage show in two steps when some were written before the submit and some after (`HistoryStep.after_submit`). A recorded proposal has no decisions, so its history is the one step of being made. The answers of a column`hidden_column_ids(viewer)` names are left out. |
| [approved_total_idr_for](methods/approved_total_idr_for.md) | IDR total of the lines `user` approved; None if one has no rate. |
| [balance_for](methods/balance_for.md) | Opening balance left if `user`'s column were followed; `lines` and `decisions` as for `approved_total_idr_for`. |
| [carried_answers](methods/carried_answers.md) | `{line pk: LineDecision}`: what `by` approved on the same termin in the last proposal the finalizer rejected it in. |
| [cash_total_idr_for](methods/cash_total_idr_for.md) | IDR total of the lines `user` approved that are paid out of cash; None if one has no rate. |
| [choose_opening_balance](methods/choose_opening_balance.md) | Rest this proposal on the balances that stand on `day`, in place of what it rested on or would take unasked. |
| [clean_title](methods/clean_title.md) | `text` trimmed and cut at `NOTE_LENGTH`: the one rule for a title a person wrote and for one made from the default name. |
| [column_refusal](methods/column_refusal.md) | `(code, message)` of why `by` may not write her own column in the phase the proposal is in, else None. |
| [column_users](methods/column_users.md) | `[(user, tier or None), ...]` for the matrix columns, `tier` being `rbac.tier(user)`. |
| [copy_decisions](methods/copy_decisions.md) | Make `to_user`'s column a copy of `from_user`'s: a line `from_user` left open is cleared too. |
| [currency_positions_for](methods/currency_positions_for.md) | `[CurrencyPosition]` of `user`'s column, one per currency, rupiah first; empty when all of it is rupiah. |
| [decide](methods/decide.md) | `by`, who sits in the matrix, approves or rejects one line; the remark is optional. |
| [decide_all](methods/decide_all.md) | `by` approves, or rejects, the lines with these ids (`among`) in their own column; returns the `AnswerPlan` done. |
| [deciders_done](methods/deciders_done.md) | Has every column that decides before the final one answered every line? Only then does the final one have starting answers. |
| [deciders_progress](methods/deciders_progress.md) | The `DecidersProgress` of the columns that decide before the final one. |
| [decisions_by_cell](methods/decisions_by_cell.md) | `{(line id, user id): LineDecision}`: the cells of this batch's matrix that hold a decision, in one query. |
| [discard](methods/discard.md) | Throw the proposal away with its lines; the installments stay, free to reuse. |
| [discard_refusal_for](methods/discard_refusal_for.md) | Why `by` cannot discard this proposal as a `DiscardRefusal`; None when they can. The one rule of the discard. |
| [download_filename](methods/download_filename.md) | The name of a file made from this proposal: its title as people see it, then `extension` ('xlsx', 'pdf'). |
| [drop_opening_balance](methods/drop_opening_balance.md) | Take `row` off what this proposal rests on, at any stage: whoever deletes that allocation decides, not this proposal. |
| [final_column_waits](methods/final_column_waits.md) | Is the proposal in review with a column ahead of the final one still to answer? |
| [finalize](methods/finalize.md) | `by`, who may finalize (the CEO), closes the batch; their column becomes the decision. |
| [get_additional_data](methods/get_additional_data.md) | What `auditlog` keeps on each row of this proposal: the stage it was at, which is no column. A delete row reads it before the events are gone (`audit.batch`), so it says how far the proposal had come when it was thrown away. |
| [has_review_column](methods/has_review_column.md) | Does `user` have a column in the review of this proposal now? The answer `review_columns` gives, for one person. |
| [hidden_column_ids](methods/hidden_column_ids.md) | Ids of the people whose column `viewer` may not read yet: whoever finalizes, until the columns ahead of hers have answered. |
| [hidden_columns](methods/hidden_columns.md) | `{batch id: ids}` of the columns `viewer` may not read yet in `batches`: the form `without_hidden` and `disputed` take. |
| [idr_by_installment](methods/idr_by_installment.md) | `{installment id: IDR amount or None}` for every line, converted once. |
| [is_trial](methods/is_trial.md) | A trial run: a demo persona made it, so its matrix is the demo people's (`here` is `seating.read()`). |
| [lines_no_longer_paid](methods/lines_no_longer_paid.md) | The lines of a recorded batch whose installment is not paid any more; none for any other batch. |
| [matrix_refusal_text](methods/matrix_refusal_text.md) | Why this batch has no approval matrix to download, as a sentence; None when it has one. |
| [may_change_lines](methods/may_change_lines.md) | Whether `by` may change the lines of a draft: the Edit level of `PROPOSALS`. Whether this is a draft is `_lock`'s. |
| [may_choose_balance](methods/may_choose_balance.md) | Whether `by` may choose the allocation this proposal rests on now: not once it is final, and with `PROPOSALS` Change. |
| [may_set_note](methods/may_set_note.md) | Whether `by` may change the title of this proposal: at any stage, with `PROPOSALS` Change. |
| [may_unlink_balance](methods/may_unlink_balance.md) | Whether `by` may take the allocation off this proposal: they may choose it, and a choice or a submit pinned one. |
| [newer_opening_balances](methods/newer_opening_balances.md) | The rows written after the ones this proposal rests on that change what stands on its day, until it is finalized. |
| [open_review_columns](methods/open_review_columns.md) | `[(user, lines left)]`: the review columns, the reviewer's own apart, that have lines without an answer. |
| [price_lines](methods/price_lines.md) | Fill `idr_by_installment` at `rates` from the lines already loaded, with `installment__ap_entry`: no query. |
| [prime_opening_balances](methods/prime_opening_balances.md) | Read what the drafts among `batches` take for today once, so a list costs a few queries and not a few per draft. The caller prefetches `balance_pins`. With two drafts nothing is taken, so nothing is read for them. |
| [prime_week_ordinals](methods/prime_week_ordinals.md) | Work out `week_ordinal` of every submitted batch in `batches` with no query. |
| [record](methods/record.md) | A recorded batch of `installments`, made by `by`, who proposes payments (Treasury); returns it. |
| [refresh_from_db](methods/refresh_from_db.md) | Memuat ulang field `PaymentBatch` dari database sekaligus menghapus cache internal pembacaan saldo pembukaan. |
| [remove_line](methods/remove_line.md) | Take one line out of the draft. The installment stays, free to reuse. |
| [remove_lines](methods/remove_lines.md) | Take lines out of the proposal under one lock, while it is at one of `stages`. The installments stay, free to reuse. |
| [return_to_draft](methods/return_to_draft.md) | Unlock a proposal under review, so Treasury may change its lines again. Any `SUBMIT` holder may, a stand-in included. |
| [review_columns](methods/review_columns.md) | The people with a column in the Treasury review, in matrix order: the holders of `REVIEW`, the reviewer among them if she holds it. |
| [review_line](methods/review_line.md) | `by` approves or rejects one line of the proposal under review, in her own column; the remark is optional. |
| [review_participant_ids](methods/review_participant_ids.md) | Ids of the people who had a column in the review, which the matrix still draws after the submit. |
| [review_progress](methods/review_progress.md) | `(decided, total)`: the lines `by` has decided, of all the lines here. `by` defaults to the reviewer; with none, nothing is decided. |
| [review_stage_ids](methods/review_stage_ids.md) | Ids of the people whose cells in the matrix are their review answers: the participants who do not also hold the final approval. |
| [seated](methods/seated.md) | The `people` who belong to this batch's matrix: the demo people in a trial run, everyone else in a real one. |
| [set_line_remark](methods/set_line_remark.md) | Replace the remark on `line` ('' for none), trimmed; refused above `PaymentBatchLine.REMARK_LENGTH`. |
| [set_note](methods/set_note.md) | Replace the title of this proposal, trimmed and cut at `NOTE_LENGTH`; '' goes back to `default_title` (`title`). |
| [stale_lines](methods/stale_lines.md) | The lines ERP has moved past, each carrying `erp_state`: 'paid' or 'taken_back'. None for a recorded batch. |
| [stale_token](methods/stale_token.md) | A digest of the lines ERP moved past, `stale` being their `(line pk, erp_state)` pairs. |
| [start_review](methods/start_review.md) | The head of Treasury (`SUBMIT`) takes the draft into review: it is locked for Treasury and `by` is its reviewer. |
| [starting_answers](methods/starting_answers.md) | `{line pk: (approved, remark)}`: what the columns before the final one answered alike, once they all answered. |
| [starting_digest](methods/starting_digest.md) | A digest of `starting_answers`, remarks included: what the finalize dialog carries, so a click writes what the person read. |
| [submit](methods/submit.md) | The reviewer sends the proposal under review to the matrix. |
| [unanswered](methods/unanswered.md) | `[(user, lines left)]`: each column of a proposal in the matrix, the final one included, that has lines still to answer. |
| [unlink_opening_balance](methods/unlink_opening_balance.md) | Take every pinned balance off this proposal, the way back from `choose_opening_balance`. |
| [vendor_total_idr](methods/vendor_total_idr.md) | `(IDR total, line count)` of the lines of this proposal whose AP is `vendor_id`'s; the total is None if one has no rate. |
| [with_starting_answers](methods/with_starting_answers.md) | `cells` (`decisions_by_cell`) and, for `viewer`, who finalizes, what the columns before hers agreed on. |

## Nested Classes

| Class | Description |
| :--- | :--- |
| `Meta` | Konfigurasi model `PaymentBatch` yang menetapkan `verbose_name` sebagai `'payment proposal'`. |

# Attributes (PaymentBatch)

| Attribute | Annotation | Description |
| :--- | :--- | :--- |
| [ANY_STATUS](ANY_STATUS.md) | - | Tuple seluruh kode status proposal termasuk `'recorded'` untuk penguncian baris di segala fase. |
| [audit_prefetch](audit_prefetch.md) | - | Tuple relasi (`events`,) yang di-prefetch oleh `audit.batch` sebelum penghapusan proposal. |
| [balance_day](balance_day.md) | - | The day this proposal is priced at: today for a draft, the day it was submitted. The day of the balances it rests on is `opening_balance_day`. |
| [created_at](created_at.md) | - | Timestamp pembuatan proposal pembayaran. |
| [created_by](created_by.md) | - | Relasi foreign key ke pengguna pembuat proposal pembayaran. |
| [default_title](default_title.md) | - | The name a proposal has before anyone titles it: the week it was submitted in, and which of that week's it was from the second on. |
| [finalized_at](finalized_at.md) | - | Timestamp penutupan akhir proposal oleh finalizer atau pencatatan batch `recorded`. |
| [finalized_by](finalized_by.md) | - | Relasi opsional ke pengguna finalizer yang menutup proposal (null untuk batch `recorded` atau yang belum final). |
| [has_matrix](has_matrix.md) | - | Whether this proposal's page draws the approval matrix (`MATRIX_STAGES`); the one rule the page, the answers panel of a line and the workbook read. |
| [is_in_review](is_in_review.md) | - | Submitted and not finalized (`status` 'in_review'), read off the two columns: unlike `status`, never the events of a draft. |
| [is_recorded](is_recorded.md) | - | Properti boolean yang bernilai benar jika `finalized_at` terisi sementara `finalized_by_id` bernilai null. |
| [label](label.md) | - | `title (#pk)`: how a proposal is named where two of them can share a title (`_shared_with`, the allocation calendar). |
| [label_suffix](label_suffix.md) | - | The part of `label` after the title: the number, which no retitling changes. |
| [LIFECYCLE](LIFECYCLE.md) | - | Tuple urutan fase hidup proposal pembayaran dari `'draft'` sampai `'finalized'`. |
| [lifecycle](lifecycle_2.md) | - | `LIFECYCLE` as (status, 'done' \| 'now' \| 'next') pairs for the path drawn in the page header; empty when recorded. |
| [MATRIX_STAGES](MATRIX_STAGES.md) | - | Tuple status proposal (`'reviewing'`, `'in_review'`, `'finalized'`) yang menampilkan approval matrix per penilai. |
| [note](note.md) | - | Judul teks proposal pembayaran yang ditampilkan dan dapat disunting. |
| [NOTE_LENGTH](NOTE_LENGTH.md) | - | Batas maksimum panjang karakter (`200`) untuk judul proposal pada `clean_title`. |
| [objects](objects.md) | - | Manager bawaan `PaymentBatch` yang menggunakan `PaymentBatchQuerySet`. |
| [opening_balance](opening_balance.md) | - | IDR cash on hand the decision is made against, or None: no balance written for the day, or one without a rate. |
| [opening_balance_day](opening_balance_day.md) | - | The day of the balances this proposal reads, the latest day any of its rows was written; None without rows. |
| [opening_balance_lines](opening_balance_lines.md) | - | `[(finance.OpeningBalance row, its IDR)]`, IDR first; empty when none was chosen or taken. |
| [opening_balance_note](opening_balance_note.md) | - | 'missing' when the proposal rests on no balance, else ''. A reader is told only that nothing was chosen or taken. |
| [opening_balance_priced](opening_balance_priced.md) | - | `opening_balance_lines` with the rate each foreign amount was priced at, and who else rests on the row, as`PricedBalance` lines. |
| [posted_range](posted_range.md) | - | `(first, last)`: the earliest and the latest day a payment of this batch turned posted in ERP, per its status log. |
| [proposed_total_idr](proposed_total_idr.md) | - | IDR total of every line; None if one line's currency has no rate. |
| [reviewed_by_id](reviewed_by_id.md) | - | The id of whoever started the review this batch went through, from the draft's lock on: also once it is submitted. |
| [reviewer](reviewer.md) | - | The user who started the review the batch is under now, or None unless its `status` is 'reviewing'. |
| [status](status.md) | - | 'draft' \| 'reviewing' \| 'in_review' \| 'finalized' \| 'recorded'. |
| [STATUS_LABELS](STATUS_LABELS.md) | - | Pemetaan kode status proposal ke label tampilannya di antarmuka, PDF, dan metrik. |
| [submitted_at](submitted_at.md) | - | Timestamp saat proposal diajukan ke approval matrix atau dicatat. |
| [title](title.md) | - | What people call the proposal: its title (`note`), or `default_title` when there is none. |
| [UNFINALIZED](UNFINALIZED.md) | - | Tuple status proposal sebelum finalisasi (`'draft'`, `'reviewing'`, `'in_review'`) ketika saldo alokasi masih dapat dipilih. |
| [UNSUBMITTED_STAGES](UNSUBMITTED_STAGES.md) | - | Tuple status proposal sebelum pengajuan (`'draft'`, `'reviewing'`) yang barisnya masih dapat dicabut oleh sync. |
| [week_ordinal](week_ordinal.md) | - | 1 for the first batch submitted in its week, 2 for the next, and so on; None for a draft and a recorded batch. |

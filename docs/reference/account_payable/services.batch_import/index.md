# account_payable.services.batch_import

A weekly list of ERP payment numbers into a payment proposal.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.batch_import`

## Remarks

ERP has no object for the run a weekly list paid together, so Treasury's list is the only record of it. Each row is
the `Number Payment` of an ERP payment (O15). The list comes pasted (numbers split by new lines, commas or tabs, as Excel
copies a column or a row) or as an .xlsx; either is read into `(row, number)` pairs and everything after that is one
path. What the list becomes follows its payments:

* all posted in ERP: a recorded batch (`PaymentBatch.record`), closed at once, since the money is out and nobody has
  a decision left to make;
* none posted: lines in the newest draft proposal (`add_installments`), a new one when there is none, for the head of Treasury to review and submit;
* a mix: both at once, the posted ones recorded and the rest in the draft. A batch with paid lines in the approval
  matrix is not made: the matrix has a cell for every line, and a paid line has nothing left to decide.

A payment of the list that has no installment is given one the way the sync gives it (`APEntry.derive_installments`,`derive_installments_of_paid`): of its own amount, so a payable with no termin, a termin paid on its own, an LC or a
SKBDN need no step by hand.

A list can be sent again, or overlap an earlier one, and sending it does no harm: a number listed twice is one payment,
and a payment whose installment already sits in a proposal (an earlier list's, one under review, one in review at
the CEO, a CEO approval) is left out and reported with the proposal that holds it (the row of the log keeps it). The same goes for a number that
cannot be added at all
(`Problem`): O15 is also a transfer between accounts, a bank fee, a payment ERP cancelled, or a payment of an AP with
no room for an installment. None of those can enter a proposal, and none is Treasury's to settle before the rest may
go in, so the rest goes in and each is listed with its reason and, when it has an AP, a link to it. Only a list that
cannot be read, is empty or too long, or loses a race for an installment is refused whole. Reading the sheet and
keeping all of it or none are `table_import`'s; the rules for an installment to enter a batch are `Installment`'s
(`refused_by_record`, `refused_by_open_batch`).

The exception to leaving a payment out is a posted payment whose installment sits on a line of a draft.
ERP has paid it, so the line leaves the draft and the installment is recorded with the other posted payments, and a list
pasted after ERP posted needs no click on the draft first.

## Classes

| Class | Description |
| :--- | :--- |
| [BatchImportResult](classes/BatchImportResult/index.md) | Dataclass turunan `TableResult` yang menampung hasil pemrosesan daftar nomor pembayaran beserta batch tujuan, hitungan penautan, dan log impor. |
| [Outcome](classes/Outcome/index.md) | What one number of the list became: `kind` is an outcome code, `batch` the proposal when it went into one. |
| [Problem](classes/Problem/index.md) | One reason a number was not added (a race for an installment, or a list that is empty or too long, has no row). |
| [UploadedNumbers](classes/UploadedNumbers/index.md) | What an upload lists, read and not imported: `numbers` is `[(row, number)]`, empty when `errors` say why not. |

## Functions

| Function | Description |
| :--- | :--- |
| [import_batch](functions/import_batch.md) | Import every payment number of `fileobj` (.xlsx, `TEMPLATE_HEADER` column) as `by`'s batch, or none. |
| [import_pasted](functions/import_pasted.md) | Import every payment number of `pasted` (see `_tokens`) as `by`'s batch, or none; a row is a line of it. |
| [outcome_text](functions/outcome_text.md) | The words for an outcome code of `PaymentNumberImportRow`: a placement's, else the problem's message. |
| [read_upload](functions/read_upload.md) | The `(row, number)` pairs of `fileobj` (.xlsx, `TEMPLATE_HEADER` column), without importing any. |
| [write_template](functions/write_template.md) | An empty import file: the header row only. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [ASKED_NOT_FOUND](attributes/ASKED_NOT_FOUND.md) | Pesan status ketika nomor pembayaran sudah ditanyakan ke ERP namun tetap tidak ditemukan di AP mana pun. |
| [COLUMN](attributes/COLUMN.md) | Nama header kolom wajib (`'Number Payment'`) untuk template impor daftar nomor pembayaran. |
| [HELD_GONE](attributes/HELD_GONE.md) | Pesan status ketika nomor pembayaran yang sempat ditahan sync saat impor sudah tidak berada dalam tahanan lagi. |
| [MAX_ROWS](attributes/MAX_ROWS.md) | Batas maksimum jumlah nomor pembayaran (`1000`) yang diterima dalam satu kali impor batch. |
| [MESSAGES](attributes/MESSAGES.md) | Pemetaan kode masalah impor nomor pembayaran ke pesan penjelas bagi Treasury. |
| [OUTCOME_LABELS](attributes/OUTCOME_LABELS.md) | Pemetaan kode hasil non-masalah pada `PaymentNumberImportRow` ke label statusnya. |
| [SEPARATORS](attributes/SEPARATORS.md) | Pola regex terkompilasi untuk memisahkan daftar nomor pembayaran berdasarkan koma atau tab. |
| [TEMPLATE_HEADER](attributes/TEMPLATE_HEADER.md) | Daftar header kolom (`['Number Payment']`) untuk berkas template Excel impor nomor pembayaran. |

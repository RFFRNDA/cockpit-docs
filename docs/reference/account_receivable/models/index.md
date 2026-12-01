# account_receivable.models

Customer invoices, credit notes and receivable entries from ERP, with the receivable lines they open and what settled them, and the follow-ups people record while collecting.

## Definition

- **Type:** Module
- **Module:** Account Receivable
- **Namespace:** `account_receivable.models`

## Remarks

Every model but `FollowUp`, `Collection` (with its `CollectionPaper`) and `FlagReview` is written by `etl_ar_invoice`
and nothing else: no row is typed in by hand, so the ERP id is the identity of each row and no source marker table (as`integration.models.ERPSourceBase`) is needed. Those are typed by people and point at the ERP document by its id, so they
outlive the sync deleting and remaking the row.

Nothing derivable is stored. What an invoice still owes, its total, its due date and whether it is paid are read
from its lines and their settlements (`InvoiceQuerySet.with_figures`, `aging`).

## Classes

| Class | Description |
| :--- | :--- |
| [Collection](classes/Collection/index.md) | What treasury keeps about collecting one document that ERP does not hold: who answers for it, when and how much it expects in, which billing papers the customer has, and how likely it is to be paid. |
| [CollectionPaper](classes/CollectionPaper/index.md) | One billing paper the customer has for a document, and the day it reached that point. |
| [Customer](classes/Customer/index.md) | One ERP commercial partner: a company with all its contacts, as ERP puts it on the receivable lines. |
| [FlagReview](classes/FlagReview/index.md) | Someone checked one flag of the watchlist on one document and said why it may stand. |
| [FollowUp](classes/FollowUp/index.md) | One entry in the log of collecting a document: a contact with the customer and what they promised, or an internal note, which may move the document to another stage without anyone being contacted. |
| [Invoice](classes/Invoice/index.md) | A posted ERP document that opens a receivable: a customer invoice, a credit note, or a receivable entry booked by hand (an opening balance, a manual entry, a receipt not matched to an invoice). One that ERP no longer holds as posted, or an entry that no longer owes anything, is deleted by the sync. |
| [InvoiceQuerySet](classes/InvoiceQuerySet/index.md) | QuerySet khusus `Invoice` untuk menganotasi angka piutang serta menyaring dokumen terbuka atau lunas. |
| [Project](classes/Project/index.md) | One ERP project an invoice line is booked to. Its own thin dictionary, as `account_payable.Project`. |
| [ReceivableLine](classes/ReceivableLine/index.md) | One receivable line of an invoice: a term of its payment, due on its own date. |
| [Settlement](classes/Settlement/index.md) | One ERP partial reconcile as it touches one receivable line. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [NO_STAGE_LABEL](attributes/NO_STAGE_LABEL.md) | Label teks bawaan (`No follow-up yet`) untuk dokumen AR sebelum memiliki entri tindak lanjut. |
| [STAGE_NUMBER](attributes/STAGE_NUMBER.md) | Kamus pemetaan nilai `FollowUp.Stage` ke nomor urut tahap penagihan dari 1 hingga 6. |
| [ZERO](attributes/ZERO.md) | Ekspresi ORM `Value(0)` bertipe `DecimalField(18, 2)` untuk nilai awal penjumlahan agregat piutang. |

# Classes (account_receivable.models)

| Class | Description |
| :--- | :--- |
| [Collection](Collection/index.md) | What treasury keeps about collecting one document that ERP does not hold: who answers for it, when and how much it expects in, which billing papers the customer has, and how likely it is to be paid. |
| [CollectionPaper](CollectionPaper/index.md) | One billing paper the customer has for a document, and the day it reached that point. |
| [Customer](Customer/index.md) | One ERP commercial partner: a company with all its contacts, as ERP puts it on the receivable lines. |
| [FlagReview](FlagReview/index.md) | Someone checked one flag of the watchlist on one document and said why it may stand. |
| [FollowUp](FollowUp/index.md) | One entry in the log of collecting a document: a contact with the customer and what they promised, or an internal note, which may move the document to another stage without anyone being contacted. |
| [Invoice](Invoice/index.md) | A posted ERP document that opens a receivable: a customer invoice, a credit note, or a receivable entry booked by hand (an opening balance, a manual entry, a receipt not matched to an invoice). One that ERP no longer holds as posted, or an entry that no longer owes anything, is deleted by the sync. |
| [InvoiceQuerySet](InvoiceQuerySet/index.md) | QuerySet khusus `Invoice` untuk menganotasi angka piutang serta menyaring dokumen terbuka atau lunas. |
| [Project](Project/index.md) | One ERP project an invoice line is booked to. Its own thin dictionary, as `account_payable.Project`. |
| [ReceivableLine](ReceivableLine/index.md) | One receivable line of an invoice: a term of its payment, due on its own date. |
| [Settlement](Settlement/index.md) | One ERP partial reconcile as it touches one receivable line. |

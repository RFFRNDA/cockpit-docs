# Classes (account_payable.models)

| Class | Description |
| :--- | :--- |
| [AgingRule](AgingRule/index.md) | From `starts_on` until the next row starts, an AP received in that stretch ages from `column`. |
| [AnswerDeadline](AnswerDeadline/index.md) | When the column of a role in the approval matrix must have answered: `days` whole days after the day the proposal was submitted, at `cutoff`. |
| [AnswerPlan](AnswerPlan/index.md) | What answering a set of lines one way does to one person's column (`PaymentBatch.answer_plan`). |
| [APEntry](APEntry/index.md) | One payable: who is paid, how much, and the document it rests on. |
| [APEntryProject](APEntryProject/index.md) | One project an AP is charged to. |
| [APEntryQuerySet](APEntryQuerySet/index.md) | Paid, cancelled, unrecognised and open follow how the AP's money went out. |
| [APEntrySource](APEntrySource/index.md) | A vendor bill an `APEntry` from ERP pays, other than the ERP payments that made it. |
| [AppliedTies](AppliedTies/index.md) | What `APEntry.apply_ties` did: payments tied, what became of the resize (`RESIZE*`), and the new amount when `RESIZED` or `REMAINDER`. |
| [ApprovalSeat](ApprovalSeat/index.md) | Where the people who hold `role` stand among the columns of the payment approval matrix, from the left. |
| [AskedPaymentNumber](AskedPaymentNumber/index.md) | A payment number a sync run for numbers read from ERP and loaded, remembered for `WINDOW`. |
| [BankSnapshot](BankSnapshot/index.md) | A snapshot of what a bank says as of a day, written by a person from the list Treasury received from it (an upload or a paste, never worked out by code): its facility (left out when whoever wrote it does not know it), the day it holds, and who wrote it and when. |
| [BillRemaining](BillRemaining/index.md) | What ERP says is left to pay on one vendor bill an AP claims (`account_move.amount_residual`, "Amount Due"). |
| [Btd](Btd/index.md) | A BTD number as the bank's Obligo list quotes it, kept once however it is spelled. |
| [CurrencyPosition](CurrencyPosition/index.md) | One currency of a proposal column: what it approves in that currency and what is left of that currency's cash. |
| [DecidersProgress](DecidersProgress/index.md) | How far the columns that decide before the final one are (`PaymentBatch.deciders_progress`). |
| [DeletionPlan](DeletionPlan/index.md) | What deleting an AP takes with it (`APEntry.deletion_plan`), read once for the dialog, the delete and the log row. |
| [DerivedInstallments](DerivedInstallments/index.md) | What `APEntry.derive_installments` did: installments made, payments tied to one that already existed, payments left without, installments that took their payment's new amount. |
| [DiscardRefusal](DiscardRefusal/index.md) | Why a person may not discard a proposal (`PaymentBatch.discard_refusal_for`): the `code` of the refusal and its sentence. |
| [ErpChangesApplied](ErpChangesApplied/index.md) | What `PaymentBatch.apply_erp_changes` did: the batch it recorded (None when no line was paid) and the line counts. |
| [ErpPartner](ErpPartner/index.md) | An ERP `res_partner` that received a payment, with the name and tax number ERP gives it. |
| [ErpPartnerPaid](ErpPartnerPaid/index.md) | What ERP shows as paid to one partner in one currency on one day: the sum, and how many payments make it. |
| [ErpPayment](ErpPayment/index.md) | One ERP payment document (`account_payment`, treasury's O15) behind an AP. |
| [ErpStateTotal](ErpStateTotal/index.md) | The ERP payments of an AP in one `state`: how many and how much. `badge` is the `(label, tone)` of `ErpPayment.badge`, so the badge partial draws a total as it draws a payment. |
| [FacilityPayment](FacilityPayment/index.md) | The facility an LC or SKBDN is paid by drawing on: its `PaymentMethod` draws on a facility exactly when it has this. |
| [FacilityUsageDocument](FacilityUsageDocument/index.md) | One SKBDN or bank guarantee of a `FacilityUsageList`, as the bank's recap writes it. |
| [FacilityUsageList](FacilityUsageList/index.md) | What the bank says its documents (SKBDN, bank guarantees) draw on a facility, as of a day: the recap Treasury receives from the Biro Fasilitas Bank, kept whole as it was uploaded. Whoever uploads it may not know the facility, so it can be left out. |
| [Grouped](Grouped/index.md) | What `Vendor.group` did: the name of the vendor that stays, the name of the one that went, and how many APs moved. |
| [HeldErpPayment](HeldErpPayment/index.md) | An ERP payment the sync keeps out of the ledger until ERP or Treasury settles why; the attention page lists it. |
| [HistoryStep](HistoryStep/index.md) | One line of a proposal's history (`PaymentBatch.approval_history`): who did something, when, and what. |
| [ImportedDocument](ImportedDocument/index.md) | The file row an AP was imported from, by the key a re-upload finds it with. |
| [Installment](Installment/index.md) | One termin of an `APEntry`: part of its amount, due on a date when it has one. |
| [InstallmentPool](InstallmentPool/index.md) | What `ErpPayment.link_installment` chooses among, read once for some APs and kept in step with the matches made. |
| [InstallmentQuerySet](InstallmentQuerySet/index.md) | QuerySet kustom untuk `Installment` yang menyaring status persetujuan, pembayaran, keterlibatan batch, dan anotasi status ERP maupun standing. |
| [InstallmentSource](InstallmentSource/index.md) | The ERP payment (`account_payment`) an `Installment` was made from by `APEntry.derive_installments`. |
| [InstrumentStatus](InstrumentStatus/index.md) | The status Treasury gives an LC or SKBDN, as it writes it (`C`, `E`, ...), and the Status UPAS and Status Dokumen the bank's recap writes (`FacilityUsageDocument.upas_status`, `UpasStage.document_status`). |
| [InstrumentTerms](InstrumentTerms/index.md) | What the bank holds against an LC or SKBDN it has opened: the cash blocked as collateral, the day it expires and its status, as Treasury types them. |
| [LineDecision](LineDecision/index.md) | One person's approve/reject on one batch line in one stage: a cell of the matrix. |
| [LineDecisionQuerySet](LineDecisionQuerySet/index.md) | QuerySet kustom untuk `LineDecision` yang memfilter sel finalizer, sel tampil di matrix, kolom tersembunyi, serta mencatat jawaban. |
| [ManualPayment](ManualPayment/index.md) | One installment paid outside ERP, as treasury recorded it. |
| [ObligoLine](ObligoLine/index.md) | One row of an Obligo list: the BTD, and the vendor and the day it falls due when whoever pasted it knows them. |
| [ObligoList](ObligoList/index.md) | What the bank says the company owes it under one facility, as of a day: the list Treasury pastes from the bank. Whoever pastes it may not know the facility, so it can be left out. |
| [PaymentBatch](PaymentBatch/index.md) | Installments treasury proposes together, decided per line in a matrix; or recorded once they were paid. |
| [PaymentBatchBalance](PaymentBatchBalance/index.md) | One balance a payment proposal rests on: a `finance.OpeningBalance` row (one source in one currency) and the rate it was priced at. |
| [PaymentBatchBalanceManager](PaymentBatchBalanceManager/index.md) | Manager kustom untuk `PaymentBatchBalance` yang selalu melakukan `select_related` pada mata uang, pencatat, dan sumber saldo. |
| [PaymentBatchEvent](PaymentBatchEvent/index.md) | One thing that happened to a proposal, who did it and when. Never edited or deleted. |
| [PaymentBatchLine](PaymentBatchLine/index.md) | One installment proposed in one batch. The AP is `installment.ap_entry`. |
| [PaymentBatchLineQuerySet](PaymentBatchLineQuerySet/index.md) | GuardedQuerySet kustom untuk `PaymentBatchLine` yang menyediakan filter baris dengan keputusan berbeda antar penilai. |
| [PaymentBatchQuerySet](PaymentBatchQuerySet/index.md) | GuardedQuerySet kustom untuk `PaymentBatch` yang mengelola filter fase proposal, penargetan draft, pengurutan, dan anotasi lini maupun posting ERP. |
| [PaymentInstrument](PaymentInstrument/index.md) | TT, LC, SKBDN, ... The list is still growing, so a lookup table rather than choices. Rows are created on first use (`named`), never by migration. |
| [PaymentMethod](PaymentMethod/index.md) | How an LC or SKBDN is paid: out of the company's cash, or by drawing on a facility (`FacilityPayment`). |
| [PaymentNumberImport](PaymentNumberImport/index.md) | One list of payment numbers sent to the import page: who sent it, when, and what each number became (`rows`). |
| [PaymentNumberImportQuerySet](PaymentNumberImportQuerySet/index.md) | QuerySet kustom untuk `PaymentNumberImport` yang memfilter jenis akun impor, menghitung ringkasan hasil baris, dan mengurutkan dari yang terbaru. |
| [PaymentNumberImportRow](PaymentNumberImportRow/index.md) | What one number of an import became: a proposal it went into, a reason it was left out, or why it was refused. |
| [PaymentPreview](PaymentPreview/index.md) | The ERP payments a row writes out (`shown`), and how many the AP has in all (`total`). |
| [PaymentProgress](PaymentProgress/index.md) | Whole percents of an AP's amount that add up to 100: paid, in a batch, and `remaining`, which is neither. |
| [PricedBalance](PricedBalance/index.md) | One balance a proposal reads, as its card and its submit dialog draw it (`PaymentBatch.opening_balance_priced`). |
| [Project](Project/index.md) | Identitas tipis satu kode proyek, dipakai sebagai target link ETL AP. |
| [ProjectSource](ProjectSource/index.md) | The ERP `project_project` row this `Project` was made from by the AP ETL. |
| [Purged](Purged/index.md) | What `APEntry.purge_unpayable` took out: the ERP ids of the payments, and whether the AP went with them. |
| [ReviewParticipant](ReviewParticipant/index.md) | A person who had a column in the Treasury review of a proposal when it was submitted. |
| [TiePair](TiePair/index.md) | One suggested tie (`APEntry.suggest_ties`): `difference` is what the payment paid above (+) or below (-) the installment and `covers`. |
| [UpasStage](UpasStage/index.md) | One stage of the UPAS of a document: the bank pays the seller at `started_on` and the company repays it at `due_on`. |
| [Vendor](Vendor/index.md) | One legal entity an AP pays. Found again by an ERP partner it holds (`sources`) or a name (`aliases`). |
| [VendorAlias](VendorAlias/index.md) | A name a vendor goes by, so the next file row or ERP payment naming it finds the same vendor. |
| [VendorAnomaly](VendorAnomaly/index.md) | Something Treasury found wrong with a vendor, open until a later review closes it. |
| [VendorAnomalyQuerySet](VendorAnomalyQuerySet/index.md) | QuerySet kustom untuk `VendorAnomaly` yang memfilter anomali terbuka maupun anomali yang ditutup sejak waktu tertentu. |
| [VendorDistinct](VendorDistinct/index.md) | Treasury's answer that two vendors whose names read alike are two vendors, so the pair is not offered again. |
| [VendorErpCode](VendorErpCode/index.md) | A code ERP gave this vendor on a payment (`account_payment.receiver_id`). Metadata, never a key. |
| [VendorReview](VendorReview/index.md) | One manual check of a vendor by Treasury: who, when, and what they noted. |
| [VendorSource](VendorSource/index.md) | This ERP partner belongs to this vendor. |
| [VendorStanding](VendorStanding/index.md) | What a vendor's invoices (its APs that are open or paid) stand at: how many of each, and three sums in rupiah. |

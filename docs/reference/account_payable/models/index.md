# account_payable.models

Mendefinisikan model ORM Django, QuerySet dan Manager kustom, kelas NamedTuple, serta aturan domain utama untuk pencatatan AP, installment, proposal pembayaran, approval matrix, instrumen LC/SKBDN, Obligo, dan rekap penggunaan fasilitas.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.models`

## Classes

| Class | Description |
| :--- | :--- |
| [AgingRule](classes/AgingRule/index.md) | From `starts_on` until the next row starts, an AP received in that stretch ages from `column`. |
| [AnswerDeadline](classes/AnswerDeadline/index.md) | When the column of a role in the approval matrix must have answered: `days` whole days after the day the proposal was submitted, at `cutoff`. |
| [AnswerPlan](classes/AnswerPlan/index.md) | What answering a set of lines one way does to one person's column (`PaymentBatch.answer_plan`). |
| [APEntry](classes/APEntry/index.md) | One payable: who is paid, how much, and the document it rests on. |
| [APEntryProject](classes/APEntryProject/index.md) | One project an AP is charged to. |
| [APEntryQuerySet](classes/APEntryQuerySet/index.md) | Paid, cancelled, unrecognised and open follow how the AP's money went out. |
| [APEntrySource](classes/APEntrySource/index.md) | A vendor bill an `APEntry` from ERP pays, other than the ERP payments that made it. |
| [AppliedTies](classes/AppliedTies/index.md) | What `APEntry.apply_ties` did: payments tied, what became of the resize (`RESIZE*`), and the new amount when `RESIZED` or `REMAINDER`. |
| [ApprovalSeat](classes/ApprovalSeat/index.md) | Where the people who hold `role` stand among the columns of the payment approval matrix, from the left. |
| [AskedPaymentNumber](classes/AskedPaymentNumber/index.md) | A payment number a sync run for numbers read from ERP and loaded, remembered for `WINDOW`. |
| [BankSnapshot](classes/BankSnapshot/index.md) | A snapshot of what a bank says as of a day, written by a person from the list Treasury received from it (an upload or a paste, never worked out by code): its facility (left out when whoever wrote it does not know it), the day it holds, and who wrote it and when. |
| [BillRemaining](classes/BillRemaining/index.md) | What ERP says is left to pay on one vendor bill an AP claims (`account_move.amount_residual`, "Amount Due"). |
| [Btd](classes/Btd/index.md) | A BTD number as the bank's Obligo list quotes it, kept once however it is spelled. |
| [CurrencyPosition](classes/CurrencyPosition/index.md) | One currency of a proposal column: what it approves in that currency and what is left of that currency's cash. |
| [DecidersProgress](classes/DecidersProgress/index.md) | How far the columns that decide before the final one are (`PaymentBatch.deciders_progress`). |
| [DeletionPlan](classes/DeletionPlan/index.md) | What deleting an AP takes with it (`APEntry.deletion_plan`), read once for the dialog, the delete and the log row. |
| [DerivedInstallments](classes/DerivedInstallments/index.md) | What `APEntry.derive_installments` did: installments made, payments tied to one that already existed, payments left without, installments that took their payment's new amount. |
| [DiscardRefusal](classes/DiscardRefusal/index.md) | Why a person may not discard a proposal (`PaymentBatch.discard_refusal_for`): the `code` of the refusal and its sentence. |
| [ErpChangesApplied](classes/ErpChangesApplied/index.md) | What `PaymentBatch.apply_erp_changes` did: the batch it recorded (None when no line was paid) and the line counts. |
| [ErpPartner](classes/ErpPartner/index.md) | An ERP `res_partner` that received a payment, with the name and tax number ERP gives it. |
| [ErpPartnerPaid](classes/ErpPartnerPaid/index.md) | What ERP shows as paid to one partner in one currency on one day: the sum, and how many payments make it. |
| [ErpPayment](classes/ErpPayment/index.md) | One ERP payment document (`account_payment`, treasury's O15) behind an AP. |
| [ErpStateTotal](classes/ErpStateTotal/index.md) | The ERP payments of an AP in one `state`: how many and how much. `badge` is the `(label, tone)` of `ErpPayment.badge`, so the badge partial draws a total as it draws a payment. |
| [FacilityPayment](classes/FacilityPayment/index.md) | The facility an LC or SKBDN is paid by drawing on: its `PaymentMethod` draws on a facility exactly when it has this. |
| [FacilityUsageDocument](classes/FacilityUsageDocument/index.md) | One SKBDN or bank guarantee of a `FacilityUsageList`, as the bank's recap writes it. |
| [FacilityUsageList](classes/FacilityUsageList/index.md) | What the bank says its documents (SKBDN, bank guarantees) draw on a facility, as of a day: the recap Treasury receives from the Biro Fasilitas Bank, kept whole as it was uploaded. Whoever uploads it may not know the facility, so it can be left out. |
| [Grouped](classes/Grouped/index.md) | What `Vendor.group` did: the name of the vendor that stays, the name of the one that went, and how many APs moved. |
| [HeldErpPayment](classes/HeldErpPayment/index.md) | An ERP payment the sync keeps out of the ledger until ERP or Treasury settles why; the attention page lists it. |
| [HistoryStep](classes/HistoryStep/index.md) | One line of a proposal's history (`PaymentBatch.approval_history`): who did something, when, and what. |
| [ImportedDocument](classes/ImportedDocument/index.md) | The file row an AP was imported from, by the key a re-upload finds it with. |
| [Installment](classes/Installment/index.md) | One termin of an `APEntry`: part of its amount, due on a date when it has one. |
| [InstallmentPool](classes/InstallmentPool/index.md) | What `ErpPayment.link_installment` chooses among, read once for some APs and kept in step with the matches made. |
| [InstallmentQuerySet](classes/InstallmentQuerySet/index.md) | QuerySet kustom untuk `Installment` yang menyaring status persetujuan, pembayaran, keterlibatan batch, dan anotasi status ERP maupun standing. |
| [InstallmentSource](classes/InstallmentSource/index.md) | The ERP payment (`account_payment`) an `Installment` was made from by `APEntry.derive_installments`. |
| [InstrumentStatus](classes/InstrumentStatus/index.md) | The status Treasury gives an LC or SKBDN, as it writes it (`C`, `E`, ...), and the Status UPAS and Status Dokumen the bank's recap writes (`FacilityUsageDocument.upas_status`, `UpasStage.document_status`). |
| [InstrumentTerms](classes/InstrumentTerms/index.md) | What the bank holds against an LC or SKBDN it has opened: the cash blocked as collateral, the day it expires and its status, as Treasury types them. |
| [LineDecision](classes/LineDecision/index.md) | One person's approve/reject on one batch line in one stage: a cell of the matrix. |
| [LineDecisionQuerySet](classes/LineDecisionQuerySet/index.md) | QuerySet kustom untuk `LineDecision` yang memfilter sel finalizer, sel tampil di matrix, kolom tersembunyi, serta mencatat jawaban. |
| [ManualPayment](classes/ManualPayment/index.md) | One installment paid outside ERP, as treasury recorded it. |
| [ObligoLine](classes/ObligoLine/index.md) | One row of an Obligo list: the BTD, and the vendor and the day it falls due when whoever pasted it knows them. |
| [ObligoList](classes/ObligoList/index.md) | What the bank says the company owes it under one facility, as of a day: the list Treasury pastes from the bank. Whoever pastes it may not know the facility, so it can be left out. |
| [PaymentBatch](classes/PaymentBatch/index.md) | Installments treasury proposes together, decided per line in a matrix; or recorded once they were paid. |
| [PaymentBatchBalance](classes/PaymentBatchBalance/index.md) | One balance a payment proposal rests on: a `finance.OpeningBalance` row (one source in one currency) and the rate it was priced at. |
| [PaymentBatchBalanceManager](classes/PaymentBatchBalanceManager/index.md) | Manager kustom untuk `PaymentBatchBalance` yang selalu melakukan `select_related` pada mata uang, pencatat, dan sumber saldo. |
| [PaymentBatchEvent](classes/PaymentBatchEvent/index.md) | One thing that happened to a proposal, who did it and when. Never edited or deleted. |
| [PaymentBatchLine](classes/PaymentBatchLine/index.md) | One installment proposed in one batch. The AP is `installment.ap_entry`. |
| [PaymentBatchLineQuerySet](classes/PaymentBatchLineQuerySet/index.md) | GuardedQuerySet kustom untuk `PaymentBatchLine` yang menyediakan filter baris dengan keputusan berbeda antar penilai. |
| [PaymentBatchQuerySet](classes/PaymentBatchQuerySet/index.md) | GuardedQuerySet kustom untuk `PaymentBatch` yang mengelola filter fase proposal, penargetan draft, pengurutan, dan anotasi lini maupun posting ERP. |
| [PaymentInstrument](classes/PaymentInstrument/index.md) | TT, LC, SKBDN, ... The list is still growing, so a lookup table rather than choices. Rows are created on first use (`named`), never by migration. |
| [PaymentMethod](classes/PaymentMethod/index.md) | How an LC or SKBDN is paid: out of the company's cash, or by drawing on a facility (`FacilityPayment`). |
| [PaymentNumberImport](classes/PaymentNumberImport/index.md) | One list of payment numbers sent to the import page: who sent it, when, and what each number became (`rows`). |
| [PaymentNumberImportQuerySet](classes/PaymentNumberImportQuerySet/index.md) | QuerySet kustom untuk `PaymentNumberImport` yang memfilter jenis akun impor, menghitung ringkasan hasil baris, dan mengurutkan dari yang terbaru. |
| [PaymentNumberImportRow](classes/PaymentNumberImportRow/index.md) | What one number of an import became: a proposal it went into, a reason it was left out, or why it was refused. |
| [PaymentPreview](classes/PaymentPreview/index.md) | The ERP payments a row writes out (`shown`), and how many the AP has in all (`total`). |
| [PaymentProgress](classes/PaymentProgress/index.md) | Whole percents of an AP's amount that add up to 100: paid, in a batch, and `remaining`, which is neither. |
| [PricedBalance](classes/PricedBalance/index.md) | One balance a proposal reads, as its card and its submit dialog draw it (`PaymentBatch.opening_balance_priced`). |
| [Project](classes/Project/index.md) | Identitas tipis satu kode proyek, dipakai sebagai target link ETL AP. |
| [ProjectSource](classes/ProjectSource/index.md) | The ERP `project_project` row this `Project` was made from by the AP ETL. |
| [Purged](classes/Purged/index.md) | What `APEntry.purge_unpayable` took out: the ERP ids of the payments, and whether the AP went with them. |
| [ReviewParticipant](classes/ReviewParticipant/index.md) | A person who had a column in the Treasury review of a proposal when it was submitted. |
| [TiePair](classes/TiePair/index.md) | One suggested tie (`APEntry.suggest_ties`): `difference` is what the payment paid above (+) or below (-) the installment and `covers`. |
| [UpasStage](classes/UpasStage/index.md) | One stage of the UPAS of a document: the bank pays the seller at `started_on` and the company repays it at `due_on`. |
| [Vendor](classes/Vendor/index.md) | One legal entity an AP pays. Found again by an ERP partner it holds (`sources`) or a name (`aliases`). |
| [VendorAlias](classes/VendorAlias/index.md) | A name a vendor goes by, so the next file row or ERP payment naming it finds the same vendor. |
| [VendorAnomaly](classes/VendorAnomaly/index.md) | Something Treasury found wrong with a vendor, open until a later review closes it. |
| [VendorAnomalyQuerySet](classes/VendorAnomalyQuerySet/index.md) | QuerySet kustom untuk `VendorAnomaly` yang memfilter anomali terbuka maupun anomali yang ditutup sejak waktu tertentu. |
| [VendorDistinct](classes/VendorDistinct/index.md) | Treasury's answer that two vendors whose names read alike are two vendors, so the pair is not offered again. |
| [VendorErpCode](classes/VendorErpCode/index.md) | A code ERP gave this vendor on a payment (`account_payment.receiver_id`). Metadata, never a key. |
| [VendorReview](classes/VendorReview/index.md) | One manual check of a vendor by Treasury: who, when, and what they noted. |
| [VendorSource](classes/VendorSource/index.md) | This ERP partner belongs to this vendor. |
| [VendorStanding](classes/VendorStanding/index.md) | What a vendor's invoices (its APs that are open or paid) stand at: how many of each, and three sums in rupiah. |

## Functions

| Function | Description |
| :--- | :--- |
| [aging_start_sql](functions/aging_start_sql.md) | The SQL twin of `APEntry.aging_start`: an expression for the day an AP's age counts from. |
| [ranking_order](functions/ranking_order.md) | The terms the AP list is put in order by, the heaviest first, on the aliases `APEntryQuerySet.ranked` makes. The one place the order is written: `ranked` orders by it and `list_figures` numbers the rows of the list by it. |
| [rule_in_force](functions/rule_in_force.md) | The row of `rows` (tuples whose first item is the day the rule starts, oldest first) that holds on `day`, None before the first. |
| [weight_tier](functions/weight_tier.md) | 'low', 'medium' or 'high' for an `APEntry.weight`; None for an AP without one. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [AGE_SCORE_BOUNDS](attributes/AGE_SCORE_BOUNDS.md) | Batas hari umur AP `(30, 60, 90, 180)` untuk menentukan skor umur dari 1 sampai 5 pada perhitungan bobot prioritas `APEntry`. |
| [AGING_RULES_KEY](attributes/AGING_RULES_KEY.md) | Kunci cache bersama untuk menyimpan timeline aturan `AgingRule`. |
| [AGING_RULES_TTL](attributes/AGING_RULES_TTL.md) | Batas waktu simpan cache aturan `AgingRule` dalam satuan detik (`60`). |
| [AWAITING_MATCH](attributes/AWAITING_MATCH.md) | Ekspresi `Q` untuk `ErpPayment` yang belum tertaut ke `Installment` dan tidak dilepas manual sehingga siap dicocokkan otomatis. |
| [COVER_SEARCH](attributes/COVER_SEARCH.md) | Batas maksimum jumlah installment sisa (`12`) untuk pencarian subset optimal pada `_covering` sebelum memakai pencocokan berurutan. |
| [DEAD_STATES](attributes/DEAD_STATES.md) | Tuple status `ErpPayment` yang dianggap mati (dibatalkan, di-reverse, atau hilang dari ERP) dan tidak dihitung sebagai pembayaran aktif. |
| [DeadlineRule](attributes/DeadlineRule.md) | NamedTuple yang merepresentasikan satu baris aturan tenggat jawaban approval (`starts_on`, `days`, `cutoff`, `pk`) hasil pembacaan `AnswerDeadline.rules`. |
| [DISCARD_NOT_PERMITTED](attributes/DISCARD_NOT_PERMITTED.md) | Kode penolakan `DiscardRefusal` (`'treasury_only'`) saat pengguna tidak memiliki hak untuk membuang proposal pembayaran. |
| [DISTINCT_GONE](attributes/DISTINCT_GONE.md) | Pesan `ValidationError` saat salah satu vendor sudah terhapus ketika penandaan `VendorDistinct.mark` dijalankan. |
| [DISTINCT_NOT_PERMITTED](attributes/DISTINCT_NOT_PERMITTED.md) | Pesan `ValidationError` saat pengguna tidak memiliki izin untuk menyatakan dua vendor berbeda melalui `VendorDistinct.mark`. |
| [ERP_BILL_SOURCE](attributes/ERP_BILL_SOURCE.md) | Konstanta `source_table` (`'account_move'`) pada `APEntrySource` untuk klaim tagihan vendor ERP. |
| [ERP_PAYMENT_SOURCE](attributes/ERP_PAYMENT_SOURCE.md) | Konstanta `source_table` (`'account_payment'`) pada `InstallmentSource` untuk installment yang dibuat otomatis dari pembayaran ERP. |
| [GROUP_GONE](attributes/GROUP_GONE.md) | Pesan `ValidationError` saat salah satu vendor sudah tidak ditemukan ketika penggabungan via `Vendor.group` dijalankan. |
| [GROUP_KEYS](attributes/GROUP_KEYS.md) | Tuple nama anotasi pengelompokan daftar AP (`'project_group'`, `'kind_rank'`) yang dihasilkan `APEntryQuerySet.with_group_keys`. |
| [GROUP_NOT_PERMITTED](attributes/GROUP_NOT_PERMITTED.md) | Pesan `ValidationError` saat pengguna tidak memiliki izin untuk menggabungkan vendor via `Vendor.group`. |
| [IDR_SCORE_BOUNDS](attributes/IDR_SCORE_BOUNDS.md) | Batas nominal dalam IDR (100 juta hingga 50 miliar) untuk menentukan skor ukuran nilai dari 1 sampai 5 pada bobot prioritas `APEntry`. |
| [INSTALLMENTS_OVER_AMOUNT](attributes/INSTALLMENTS_OVER_AMOUNT.md) | Template pesan `ValidationError` ketika total nominal installment melebihi nominal `APEntry`. |
| [KIND_FILTER_LABELS](attributes/KIND_FILTER_LABELS.md) | Pemetaan kunci filter jenis AP (`goods`, `services`, `other`) ke label tampilannya masing-masing. |
| [KIND_FILTERS](attributes/KIND_FILTERS.md) | Pemetaan kunci filter jenis AP (`goods`, `services`, `other`) ke tuple nilai `payment_kind` yang dicakupnya. |
| [KIND_HEADING](attributes/KIND_HEADING.md) | Judul kolom atau grup jenis barang/jasa (`'Goods / services'`) pada tampilan daftar AP. |
| [KIND_LABELS](attributes/KIND_LABELS.md) | Pemetaan kode `payment_kind` (`'AD'`, `'AS'`, `'both'`, `''`) ke label tampilannya (`Goods`, `Services`, `Goods and services`, `Other`). |
| [KNOWN_STATES](attributes/KNOWN_STATES.md) | Tuple seluruh status `ErpPayment` yang sudah dikenali (draft, paid, dan `DEAD_STATES`). |
| [LEGACY_IMPORT_SOURCE](attributes/LEGACY_IMPORT_SOURCE.md) | Konstanta `source_table` lama (`'instrument_import'`) pada `APEntrySource` untuk menandai AP impor LC/SKBDN sebelum bermigrasi ke `ImportedDocument`. |
| [LINE_CANCELLED_REFUSAL](attributes/LINE_CANCELLED_REFUSAL.md) | Pesan penolakan persetujuan ketika pembayaran ERP untuk baris proposal sudah dibatalkan di ERP. |
| [LINE_PAID_REFUSAL](attributes/LINE_PAID_REFUSAL.md) | Pesan penolakan persetujuan ketika baris proposal sudah dibayar di ERP. |
| [MAX_INSTALLMENT_ROWS](attributes/MAX_INSTALLMENT_ROWS.md) | Batas maksimum jumlah baris installment (`2000`) dalam satu operasi `APEntry.set_installments`. |
| [NUMBERS_SEPARATOR](attributes/NUMBERS_SEPARATOR.md) | Karakter kontrol pemisah (ASCII 0x1F) yang dipakai untuk menggabungkan nomor pembayaran pada `APEntryQuerySet.with_payment_numbers`. |
| [PAID_BY_CASH](attributes/PAID_BY_CASH.md) | Konstanta nilai pilihan (`'cash'`) pada dialog penambahan proposal untuk menandai LC atau SKBDN dibayar dengan kas perusahaan. |
| [PAYMENT_KINDS](attributes/PAYMENT_KINDS.md) | Tuple terurut kode `payment_kind` (`'AD'`, `'AS'`, `'both'`, `''`) sesuai urutan tampilan grup pada daftar AP. |
| [PAYMENT_PREVIEW](attributes/PAYMENT_PREVIEW.md) | Jumlah maksimum nomor pembayaran ERP (`2`) yang ditampilkan per baris pada ringkasan `PaymentPreview`. |
| [UNTIED](attributes/UNTIED.md) | Ekspresi `Q` untuk memfilter `ErpPayment` yang belum tertaut ke `Installment` mana pun. |
| [VENDOR_PAIR_GONE](attributes/VENDOR_PAIR_GONE.md) | Kode `ValidationError` (`'gone'`) saat salah satu dari dua vendor sudah hilang sebelum aksi pengelompokan atau penandaan berbeda. |
| [VENDOR_PAIR_NOT_PERMITTED](attributes/VENDOR_PAIR_NOT_PERMITTED.md) | Kode `ValidationError` (`'treasury_only'`) saat pengguna tidak berwenang mengelola pasangan vendor. |
| [VENDOR_PAIR_SAME](attributes/VENDOR_PAIR_SAME.md) | Kode `ValidationError` (`'same_vendor'`) saat dua ID vendor yang dikirim untuk operasi pasangan ternyata merujuk vendor yang sama. |
| [VENDOR_PAIR_SAME_TEXT](attributes/VENDOR_PAIR_SAME_TEXT.md) | Pesan `ValidationError` ketika pengguna mencoba menggabungkan satu vendor dengan dirinya sendiri. |
| [WEIGHT_TIER_BOUNDS](attributes/WEIGHT_TIER_BOUNDS.md) | Batas ambang nilai bobot `(5, 12)` untuk mengelompokkan tingkat prioritas AP menjadi `low`, `medium`, atau `high` pada `weight_tier`. |

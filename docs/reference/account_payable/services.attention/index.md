# account_payable.services.attention

What waits for Treasury to look at, for the attention page and the count on the AP list.

## Definition

- **Type:** Module
- **Module:** Account Payable
- **Namespace:** `account_payable.services.attention`

## Remarks

Eight kinds, from seven sources. A payment the sync holds back has no `ErpPayment`, so `HeldErpPayment` is the only
record of it. A payment already behind an AP that ERP reads as no payable (`ErpPayment.kind`) is still in the
ledger when something holds the AP (a submitted payment proposal, a payment recorded as paid, a plan of Treasury's
own); the sync removes the rest (`APEntry.purge_unpayable`, asked by `APEntryLoader._purge_no_payable`). A payment
that sits beside one of the other kind (with a partner, or without) is marked by the sync (`ErpPayment.misjoined_since`)
while Treasury's work on it keeps it there. Two are read from the installments: one the CEO approved whose payment ERP
took back (the approval is on hold), and one on a line of a recorded proposal whose payment ERP took back since (the
proposal says more went out than did). Both leave by themselves when a payment is tied to the installment again.

The sixth is no leftover of the sync: a line of an Obligo list that stands whose BTD is on no payment yet, or only on a
payment of another vendor (`obligo_check.Verdict.problem`), or that leaves its vendor or its due date empty
(`ObligoLine.gaps`). Either the bank wrote the number or the vendor wrongly, or the payment has not come in, or whoever
pasted the list did not know the rest. It leaves by itself when the line is corrected or filled in, the list is replaced
or deleted, or a payment that fits comes in. Nothing is stored for the last three kinds.

The seventh is two vendors whose names read alike (`vendor_lookalikes`): ERP wrote one company two ways, and only Treasury
can say whether it is one vendor (it is a row only for whoever holds `rbac.VENDORS` at Edit). It leaves when they are grouped (`Vendor.group`) or marked as two
(`VendorDistinct`), and when a name is corrected they no longer read alike. Only the answer is stored.

The eighth is a document of a facility usage list that stands that the APs or ERP do not bear out (`facility_usage_check`): no AP
for it, an AP only the sync made, an AP of another vendor or project, an AP not marked opened or due another day, a repaid
UPAS stage with no debit in ERP, or a debit in ERP for a document the bank lists as not repaid. It is a row for whoever
reads Facility usage (`rbac.FACILITY` at View) and leaves by itself when the AP is typed, corrected or marked opened, the
sync reads the debit, or the list is replaced or deleted. Nothing is stored for it.

## Classes

| Class | Description |
| :--- | :--- |
| [Waiting](classes/Waiting/index.md) | One row of the attention table, whichever source it came from. |

## Functions

| Function | Description |
| :--- | :--- |
| [action](functions/action.md) | What Treasury does about a held payment. The APs of a document the sync holds twice it joins by itself; when it cannot (`APEntry.absorb_refusal`), the row says why, since a person settles that on the AP pages. |
| [held_approvals](functions/held_approvals.md) | Installments the CEO approved whose payment ERP took back (`InstallmentQuerySet.taken_back`). |
| [held_payments](functions/held_payments.md) | The payments the sync holds back, oldest first. |
| [ledger_payments](functions/ledger_payments.md) | The live ERP payments behind an AP that ERP reads as no payable, with the AP they sit under. |
| [lookalike_pairs](functions/lookalike_pairs.md) | The pairs of vendors whose names read alike and that Treasury has not said are two, the most alike first. |
| [misjoined_payments](functions/misjoined_payments.md) | The live ERP payments the sync keeps in an AP beside a payment of the other kind because Treasury made something of them. |
| [named](functions/named.md) | What a held payment waits on, as Treasury finds it: the remainder's number, the APs that hold its document with their vendor and where each came from, or the number and state of each payment it was counted against (a posted one cannot be lowered, so the state matters). Nothing for a hold that waits on none. |
| [obligo_lines](functions/obligo_lines.md) | The lines of the Obligo lists that stand (`ObligoList.standing_on`) that have a problem or leave a cell empty, oldest first, each with its `verdict`. In memory, since which lines have a problem is found by comparing them with the payments. |
| [taken_back_records](functions/taken_back_records.md) | Installments on a line of a recorded proposal that are not paid any more: ERP took the payment back or let it go. |
| [usage_findings](functions/usage_findings.md) | What the APs and ERP do not bear out of the documents of the facility usage lists that stand (`FacilityUsageList.standing_on`), one finding each, oldest document first. In memory, since which documents have a finding is found by comparing them with the register and the debits (a few queries however many documents there are). |
| [waiting_count](functions/waiting_count.md) | How many rows wait for Treasury, the eight kinds together (see `waiting_rows` for which are built). |
| [waiting_rows](functions/waiting_rows.md) | Every payment that waits, the held ones first: the rows of the attention table. |
| [why](functions/why.md) | The reason a payment is held, with what it waits on in brackets: the words of a row here and of the import page. |

## Attributes

| Attribute | Description |
| :--- | :--- |
| [DOCUMENT_TWICE_SETTLE](attributes/DOCUMENT_TWICE_SETTLE.md) | Template pesan tindakan ketika dua AP memegang dokumen LC/SKBDN yang sama dan sync tidak dapat menggabungkannya secara otomatis. |
| [HELD_APPROVAL_ACTION](attributes/HELD_APPROVAL_ACTION.md) | Pesan tindakan untuk persetujuan yang tertahan agar pembayaran pengganti di ERP ditautkan ke installment di halaman AP. |
| [HELD_APPROVAL_WHY](attributes/HELD_APPROVAL_WHY.md) | Pesan alasan untuk installment yang persetujuannya ditahan karena pembayarannya diambil kembali oleh ERP. |
| [HELD_NAMED](attributes/HELD_NAMED.md) | Batas jumlah pembayaran pembanding (`6`) yang ditampilkan namanya sebelum sisanya diringkas sebagai angka tambahan. |
| [HOLD_ACTIONS](attributes/HOLD_ACTIONS.md) | Pemetaan setiap alasan penahanan `HeldErpPayment.reason` ke teks tindakan yang perlu diambil oleh Treasury. |
| [HOLD_WHY](attributes/HOLD_WHY.md) | Pemetaan teks alasan khusus penahanan pembayaran (`HOLD_OVER_THE_BILL`) sesuai perhitungan sync. |
| [LEDGER_ACTION](attributes/LEDGER_ACTION.md) | Pesan tindakan untuk pembayaran non-payable di ledger yang masih tertahan oleh proposal, pembayaran manual, ikatan tangan, atau rencana termin. |
| [LEDGER_REASONS](attributes/LEDGER_REASONS.md) | Pemetaan setiap `kind` non-payable pada `ErpPayment` ke alasan mengapa pembayaran tidak dianggap tagihan vendor. |
| [LOOKALIKE_ACTION](attributes/LOOKALIKE_ACTION.md) | Pesan tindakan bagi pasangan vendor bernama mirip agar memilih satu nama jika keduanya adalah vendor yang sama. |
| [LOOKALIKE_WHY](attributes/LOOKALIKE_WHY.md) | Template pesan alasan yang mencantumkan nama serta jumlah AP milik kedua vendor yang namanya mirip. |
| [MISJOINED_ACTIONS](attributes/MISJOINED_ACTIONS.md) | Pemetaan status penahanan `ErpPayment.treasury_kept` ke pesan tindakan untuk memisahkan pembayaran tergabung yang berbeda jenis. |
| [MISJOINED_WHY](attributes/MISJOINED_WHY.md) | Pesan alasan untuk pembayaran yang berada di satu AP bersama pembayaran jenis lain (berpartner vs tanpa partner). |
| [OBLIGO_ACTIONS](attributes/OBLIGO_ACTIONS.md) | Pemetaan kode masalah pemeriksaan BTD Obligo (`MISSING`, `OTHER_VENDOR`) ke pesan tindakan perbaikannya. |
| [OBLIGO_GAPS_ACTION](attributes/OBLIGO_GAPS_ACTION.md) | Pesan tindakan standar agar pengguna melengkapi sel yang kosong pada baris di halaman Obligo. |
| [TAKEN_BACK_RECORD_ACTION](attributes/TAKEN_BACK_RECORD_ACTION.md) | Pesan tindakan bagi baris proposal tercatat yang pembayarannya ditarik kembali di ERP untuk diperiksa atau ditautkan ke pembayaran baru. |
| [TAKEN_BACK_RECORD_WHY](attributes/TAKEN_BACK_RECORD_WHY.md) | Pesan alasan bagi baris proposal tercatat yang pembayarannya telah diambil kembali oleh ERP sejak dicatat. |
| [USAGE_ACTIONS](attributes/USAGE_ACTIONS.md) | Pemetaan setiap kode temuan `facility_usage_check` ke instruksi tindakan perbaikan di AP, ERP, atau rekap bank. |

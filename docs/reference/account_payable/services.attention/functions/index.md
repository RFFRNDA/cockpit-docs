# Functions (account_payable.services.attention)

| Function | Description |
| :--- | :--- |
| [action](action.md) | What Treasury does about a held payment. The APs of a document the sync holds twice it joins by itself; when it cannot (`APEntry.absorb_refusal`), the row says why, since a person settles that on the AP pages. |
| [held_approvals](held_approvals.md) | Installments the CEO approved whose payment ERP took back (`InstallmentQuerySet.taken_back`). |
| [held_payments](held_payments.md) | The payments the sync holds back, oldest first. |
| [ledger_payments](ledger_payments.md) | The live ERP payments behind an AP that ERP reads as no payable, with the AP they sit under. |
| [lookalike_pairs](lookalike_pairs.md) | The pairs of vendors whose names read alike and that Treasury has not said are two, the most alike first. |
| [misjoined_payments](misjoined_payments.md) | The live ERP payments the sync keeps in an AP beside a payment of the other kind because Treasury made something of them. |
| [named](named.md) | What a held payment waits on, as Treasury finds it: the remainder's number, the APs that hold its document with their vendor and where each came from, or the number and state of each payment it was counted against (a posted one cannot be lowered, so the state matters). Nothing for a hold that waits on none. |
| [obligo_lines](obligo_lines.md) | The lines of the Obligo lists that stand (`ObligoList.standing_on`) that have a problem or leave a cell empty, oldest first, each with its `verdict`. In memory, since which lines have a problem is found by comparing them with the payments. |
| [taken_back_records](taken_back_records.md) | Installments on a line of a recorded proposal that are not paid any more: ERP took the payment back or let it go. |
| [usage_findings](usage_findings.md) | What the APs and ERP do not bear out of the documents of the facility usage lists that stand (`FacilityUsageList.standing_on`), one finding each, oldest document first. In memory, since which documents have a finding is found by comparing them with the register and the debits (a few queries however many documents there are). |
| [waiting_count](waiting_count.md) | How many rows wait for Treasury, the eight kinds together (see `waiting_rows` for which are built). |
| [waiting_rows](waiting_rows.md) | Every payment that waits, the held ones first: the rows of the attention table. |
| [why](why.md) | The reason a payment is held, with what it waits on in brackets: the words of a row here and of the import page. |
